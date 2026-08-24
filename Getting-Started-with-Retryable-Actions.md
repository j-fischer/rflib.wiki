## What are Retryable Actions

Retryable Actions is a concept of building asynchronous, custom actions that have a chance of failing in their execution, but are crucial to the operations of the org and should therefore be re-executed. A common example for such a use case is a web service based integration where a callout is made from Salesforce to a 3rd party system, i.e. Order Management System. 

Best practices for retries are that they should be time delayed with an increase interval between attempts. This is really hard to do on the Salesforce platform because of the transactional nature of requests. 

## How to Use Retryable Actions

Retryable Actions have multiple stages (transactions) during their execution:
1. Identification of an Action event
2. Action Execution
3. Action Re-Execution (up to 8 times if required)

Each stage is consists of the following: 

1. An event occurs that triggers a Retryable Action. This could be the update to a record, i.e. the Status of an Order to go from "Pending" to "Approved". The handler for the event will create a `rflib_Retryable_Action__e` (or `rflib_Retryable_Action_After_Commit__e`, see below) platform event record and submit it. The record will contain an Action name, Record ID and optionally some additional information. I have used the Retryable Action Platform Event to include an entire set of records serialized as JSON, so that than Update on those records can be performed asynchronously. 

2. When the event is fired, a trigger is invoked that will look at the Retryable Action Configuration Custom Metadata object for registered Handlers. Each handler is an Apex class that implements the `rflib_RetryableActionHandler` interface. Each registered handler for a given action will be invoked with the batch of records for the given event. 

3. Should there be an error with any record in the batch, the framework with catch the exception, log it, and then throw an `EventBus.RetryableException` that will terminate the entire batch and mark it for a retry. This process can repeat up to 8 times after which the batch is considered failed. RFLIB will start logging `WARN` messages at the 6th attempt, so that the operations team can be notified. 

## Publish Immediately vs. Publish After Commit

RFLIB-TF ships two Platform Events for Retryable Actions. Both share the same fields, the same `rflib_Retryable_Action_Config__mdt` configuration, the same handler interface, the same retry behavior, and the same `rflib_Disable_All_Retryable_Actions` feature switch — they only differ in when the event is delivered relative to the publishing transaction:

* **`rflib_Retryable_Action__e`** uses Salesforce's default `Publish Immediately` behavior. The event is delivered to subscribers even if the publishing transaction is later rolled back. Use this when the action does not depend on the publishing transaction's records being committed.
* **`rflib_Retryable_Action_After_Commit__e`** uses `Publish After Commit` behavior. The event is only delivered once the publishing transaction has committed successfully. Use this when your handler looks up or relies on records from the publishing transaction, e.g. a record lookup by ID that would otherwise race the commit. See Salesforce's [Considerations for Firing Events After the Transaction Is Committed](https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_subscribe_apex_refire.htm) for background.

Publish whichever event fits your use case; no other configuration is required to switch between them.

## The `rflib_RetryableAction` Wrapper

> **Breaking change:** As of RFLIB-TF 4.0.0, `rflib_RetryableActionHandler.execute()` receives a `List<rflib_RetryableAction>` instead of a `List<rflib_Retryable_Action__e>`. Existing handlers need a code change **and** a phased deployment — see [Upgrading to RFLIB-TF 4.0.0](#upgrading-to-rflib-tf-400).

Because handlers can now receive either event type, RFLIB introduces `rflib_RetryableAction`, a read-only data object that wraps either Platform Event and exposes a single, event-agnostic API:

* `Action`, `Record_ID`, `Additional_Record_ID`, `Additional_Details` — the custom fields, named after their field API names but **without** the `__c` suffix (Apex does not allow consecutive underscores in identifiers).
* `ReplayId`, `EventUuid` — the standard Platform Event fields.
* `event` — the raw underlying `SObject` (either `rflib_Retryable_Action__e` or `rflib_Retryable_Action_After_Commit__e`), in case a handler needs to branch on the concrete event type.

Two constructs let you create instances, which is mostly useful in unit tests:

* `new rflib_RetryableAction(SObject evt)` — wraps a single event of either type.
* `rflib_RetryableAction.fromEvents(List<SObject> events)` — wraps a whole list in one call.

To migrate an existing handler, update the `execute()` signature and drop the `__c` suffix from field access:

```apex
// Before
public void execute(List<rflib_Retryable_Action__e> actions) {
    for (rflib_Retryable_Action__e evt : actions) {
        String recordId = evt.Record_ID__c;
        ...
    }
}

// After
public void execute(List<rflib_RetryableAction> actions) {
    for (rflib_RetryableAction action : actions) {
        String recordId = action.Record_ID;
        ...
    }
}
```

## Upgrading to RFLIB-TF 4.0.0

### What actually changes in your code

The entire migration is three mechanical edits:

| # | Where | Change |
|---|-------|--------|
| 1 | Handler `execute()` signature | `List<rflib_Retryable_Action__e>` → `List<rflib_RetryableAction>` |
| 2 | Field access inside the body | drop the `__c` suffix: `evt.Record_ID__c` → `action.Record_ID` |
| 3 | `rflib_RetryableActionManager.dispatch(Map<...>)` call sites, if you have any | map value type → `List<rflib_RetryableAction>` |

Everything else in this section exists for one reason: **those edits cannot be deployed in the same step as the package install.** The runbook below splits them into a "before" edit and an "after" edit around the install.

### The runbook at a glance

| Step | What you do | Where |
|------|-------------|-------|
| 0 | Find every handler, mock, and `dispatch()` call site | repo + org |
| 1 | Stop the publishers and let the event bus drain | your code / automation |
| 2 | Deactivate the `rflib_Retryable_Action_Config__mdt` records | Setup or metadata deploy |
| 3 | **Edit #1:** delete the `implements` clause from your handlers | Apex deploy |
| 4 | Install RFLIB, RFLIB-FS, RFLIB-TF (in that order) | `sf package install` |
| 5 | **Edit #2:** restore `implements` with the new signature | Apex deploy |
| 6 | Reactivate the config records, restart publishers, verify | Setup + smoke test |

Plan Steps 1–6 as a single maintenance window, and rehearse the whole sequence in a sandbox that matches your production package versions first. Adopting `Publish After Commit` is optional and belongs in a **later** release — see the section after the runbook.

> ### ⚠️ Why this takes two deploys
>
> Installing a package recompiles **all** Apex in the org. Your existing handler no longer satisfies the changed interface, so the install fails on a dependent-class compile error and rolls back. You also cannot fix the code first, because `rflib_RetryableAction` does not exist in the org until RFLIB-TF 4.0.0 is installed. Step 3 breaks the compile-time dependency so the install can succeed; Step 5 puts it back.
>
> **Do not** work around this by creating your own placeholder class named `rflib_RetryableAction`. RFLIB is an unlocked package **without a namespace**, so a subscriber-owned class of that name collides with the package's own class and the install will fail.

### Step 0: Find everything that needs to change

Search your repository:

```bash
grep -rn "rflib_RetryableActionHandler\|rflib_Retryable_Action__e\|rflib_RetryableActionManager.dispatch" force-app/
```

Then check the org, because the configuration is what the framework actually instantiates — a handler registered there but missing from your repo will still break the install:

```bash
sf data query -q "SELECT Class_Name__c, Action_Name__c, Active__c FROM rflib_Retryable_Action_Config__mdt" -o <your_org_alias>
```

Without the CLI: **Setup → Custom Metadata Types → Retryable Action Config → Manage Records**.

You are looking for four things:

* handler classes that implement `rflib_RetryableActionHandler`
* `@IsTest` mock classes that implement the same interface
* Apex tests that build `rflib_Retryable_Action__e` records and call `execute()` directly
* any code calling `rflib_RetryableActionManager.dispatch(...)`

### Step 1: Stop the publishers

Stop whatever publishes your Retryable Action events — Apex, Flow, integration users — and let the event bus drain.

> **Disabling handlers discards actions, it does not queue them.** With no active handler configured (or with the `rflib_Disable_All_Retryable_Actions` feature switch on), the trigger still consumes the event and completes successfully. Nothing is retried and nothing is replayed, so any action published during the migration window is lost.

### Step 2: Deactivate the configuration records

Set `Active__c` to `false` on every `rflib_Retryable_Action_Config__mdt` record for the handlers you are migrating. These are Custom Metadata records, so you have two options:

* **Setup:** **Setup → Custom Metadata Types → Retryable Action Config → Manage Records →** open each record and uncheck **Active**.
* **Metadata deploy:** flip the value in the `.md-meta.xml` file and deploy it.

```xml
<values>
    <field>Active__c</field>
    <value xsi:type="xsd:boolean">false</value>
</values>
```

**Do this before Step 3.** The framework resolves handlers by class name and casts the instance to the interface:

```apex
// rflib_RetryableActionManager, getHandlers()
rflib_RetryableActionHandler handler = (rflib_RetryableActionHandler) handlerType.newInstance();
```

That cast sits **outside** the try/catch that guards handler execution, so once Step 3 removes the `implements` clause, an incoming event would throw an uncaught `TypeException` out of the trigger. Deactivating the configuration first means the class is never looked up at all.

### Step 3: Edit #1 — remove the `implements` clause

Deploy your handler classes with `implements rflib_RetryableActionHandler` deleted. **Keep the class and its entire method body** — do not delete the class, because a destructive deploy is slower and harder to reverse.

```apex
// Before — what is in your org today
public class OrderSyncActionHandler implements rflib_RetryableActionHandler {

    private static final rflib_Logger LOGGER = rflib_LoggerUtil.getFactory().createLogger('OrderSyncActionHandler');

    public void execute(List<rflib_Retryable_Action__e> actions) {
        List<String> orderIds = new List<String>();
        for (rflib_Retryable_Action__e evt : actions) {
            LOGGER.info('Syncing order {0}', new Object[] { evt.Record_ID__c });
            orderIds.add(evt.Record_ID__c);
        }
        OrderSyncService.send(orderIds);
    }
}
```

```apex
// Deploy this temporarily, before the package upgrade.
// Exactly one clause is deleted; the body is untouched.
public class OrderSyncActionHandler {

    private static final rflib_Logger LOGGER = rflib_LoggerUtil.getFactory().createLogger('OrderSyncActionHandler');

    public void execute(List<rflib_Retryable_Action__e> actions) {
        List<String> orderIds = new List<String>();
        for (rflib_Retryable_Action__e evt : actions) {
            LOGGER.info('Syncing order {0}', new Object[] { evt.Record_ID__c });
            orderIds.add(evt.Record_ID__c);
        }
        OrderSyncService.send(orderIds);
    }
}
```

Do the same for your `@IsTest` mocks:

```apex
@IsTest
public class MockOrderSyncHandler {          // 'implements rflib_RetryableActionHandler' removed
    ...
}
```

```bash
sf project deploy start -d force-app -o <your_org_alias>
```

After this deploy, nothing in the org references `rflib_RetryableActionHandler` and the package upgrade can compile.

### Step 4: Install the packages

RFLIB-TF 4.0.0 also raised its dependency floors, so this is a multi-package release. Install in this order:

| Order | Package | Minimum version required by RFLIB-TF 4.0.0 |
|-------|---------|--------------------------------------------|
| 1 | RFLIB | `10.0.0` |
| 2 | RFLIB-FS | `4.0.0` |
| 3 | RFLIB-TF | `4.0.0` |

```bash
sf package install --package <RFLIB_package_version_id> -w 20 -o <your_org_alias>
sf package install --package <RFLIB-FS_package_version_id> -w 20 -o <your_org_alias>
sf package install --package <RFLIB-TF_package_version_id> -w 20 -o <your_org_alias>
```

The version IDs and install links for each release are in the [CHANGELOG](https://github.com/j-fischer/rflib/blob/master/CHANGELOG.md). Note that the RFLIB `11.x` line carries its own breaking changes — if you still use the Salesforce Functions logger, read [Getting Started with Salesforce Functions](Getting-Started-with-Salesforce-Functions) before going past `10.x`.

**If the install fails, you are not stuck.** The org is still on the pre-4.0.0 package and your handler bodies are intact: re-add the old `implements` clause, redeploy, reactivate the configuration records from Step 2, and you are back where you started.

### Step 5: Edit #2 — restore `implements` with the new signature

Same class as Step 3, now in its final form. Two things change: the parameter type, and the `__c` suffixes.

```apex
// Deploy this after the package upgrade
public class OrderSyncActionHandler implements rflib_RetryableActionHandler {

    private static final rflib_Logger LOGGER = rflib_LoggerUtil.getFactory().createLogger('OrderSyncActionHandler');

    public void execute(List<rflib_RetryableAction> actions) {
        List<String> orderIds = new List<String>();
        for (rflib_RetryableAction action : actions) {
            LOGGER.info('Syncing order {0}', new Object[] { action.Record_ID });
            orderIds.add(action.Record_ID);
        }
        OrderSyncService.send(orderIds);
    }
}
```

**Find and replace inside the body:**

| Before | After |
|--------|-------|
| `evt.Action__c` | `action.Action` |
| `evt.Record_ID__c` | `action.Record_ID` |
| `evt.Additional_Record_ID__c` | `action.Additional_Record_ID` |
| `evt.Additional_Details__c` | `action.Additional_Details` |
| `evt.ReplayId` | `action.ReplayId` (name unchanged) |
| `evt.EventUuid` | `action.EventUuid` (name unchanged) |
| the event record itself | `action.event` |

**If the body is large and you would rather not touch it,** keep your existing method and add a thin adapter:

```apex
public void execute(List<rflib_RetryableAction> actions) {
    List<rflib_Retryable_Action__e> events = new List<rflib_Retryable_Action__e>();
    for (rflib_RetryableAction action : actions) {
        events.add((rflib_Retryable_Action__e) action.event);
    }
    executeLegacy(events);      // your original, unchanged method
}
```

This only works while you publish `rflib_Retryable_Action__e`; the cast throws once the same action is published as `rflib_Retryable_Action_After_Commit__e`. Treat it as a bridge, not a destination.

**Update your unit tests.** `rflib_RetryableAction` can be built directly from either event type, so tests stay close to what they were:

```apex
@IsTest
static void testExecute() {
    List<rflib_RetryableAction> actions = rflib_RetryableAction.fromEvents(new List<SObject> {
        new rflib_Retryable_Action__e(Action__c = 'OrderSync', Record_ID__c = orderId)
    });

    new OrderSyncActionHandler().execute(actions);
    ...
}
```

For a single action, `new rflib_RetryableAction(new rflib_Retryable_Action__e(...))` works just as well. Restore the `implements` clause on your mocks at the same time, with the new signature.

**Update `dispatch()` call sites,** if Step 0 found any:

* `dispatch(Map<String, List<rflib_Retryable_Action__e>>)` is now `dispatch(Map<String, List<rflib_RetryableAction>>)`. Apex generics are not covariant for `Map`, so these call sites **must** be updated or they will not compile.
* `dispatch(List<rflib_Retryable_Action__e>)` is now `dispatch(List<SObject>)`. Existing call sites keep compiling, because Apex allows a `List` of a concrete SObject type where a `List<SObject>` is expected.

> **Tip:** prepare this branch *before* the maintenance window. Steps 3 and 5 are the same files in two states, so having both commits ready turns the window into two deploys and an install instead of an editing session.

### Step 6: Reactivate and verify

1. Set `Active__c` back to `true` on the configuration records (same two options as Step 2).
2. Re-enable your publishers.
3. Publish one action end to end and confirm the handler ran — the `rflib_RetryableActionManager` log statements show up in the Log Monitor.

## Adopting `Publish After Commit` (optional, later release)

Once you are back on a working 4.0.0 baseline, switching an action to the after-commit event is a one-line change at each publish site, with no configuration, handler, or feature switch change:

```apex
// Before
EventBus.publish(new rflib_Retryable_Action__e(Action__c = 'AsyncDataImport', Record_ID__c = recordId));

// After
EventBus.publish(new rflib_Retryable_Action_After_Commit__e(Action__c = 'AsyncDataImport', Record_ID__c = recordId));
```

Both events can be published side by side, so you can cut over one action at a time.

> **Check object permissions before you cut over.** `rflib_Retryable_Action_After_Commit__e` is a separate object from `rflib_Retryable_Action__e`, so any access you granted for the original event does **not** apply to it, and RFLIB-TF ships no permission sets for either. Mirror whatever you granted for `rflib_Retryable_Action__e` onto the new event for the users, integration users, and Flow running users that publish it.
>
> Publishing is governed by the `Create` permission on the event object, which applies when you publish from a user-mode context such as Flow, the REST/SOAP API, or as a guest or community user. Publishing from Apex through `EventBus.publish()` runs in system mode and is **not** blocked by a missing `Create` permission, so a handler chain driven entirely from Apex needs no permission changes at all.
>
> Subscribing needs nothing either: the RFLIB trigger runs as the Automated Process entity, or as the user configured through [Platform Event Subscriber Configuration](https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_platformeventsubscriberconfig.htm).

Keep this in its own release. The upgrade runbook is high-risk but behavior-neutral; the switch to after-commit publishing is low-risk but changes delivery timing. Separating them keeps a failure unambiguous.

## Consideration and Best Practices

Consider the following when designing your Retryable Actions and handlers:

* Salesforce expects the entire batch of Platform Events to fail and be retried, not just a single record. This means that operations for one event record can succeed before failing for the second record. However, in this situation, both records would be sent back for a retry at a later point. This means that **all processes attached to a Retryable Action MUST be idempotent**. This is especially important for web services, where the idempotency should be defined in the contract of the endpoint. 

* It is also recommended that each Action should only have a single handler. If more activities are needed in response to an event, it is recommended to consider the creation of multiple actions and handlers, so that the functionality is as much decoupled as possible. 

* Consider using the [Platform Event Subscriber Configuration](https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_platformeventsubscriberconfig.htm) to set a maximum batch size for Retryable Actions, or to assign a specific Salesforce user account for the execution. The user account can be important if there is business logic in your org looking for specific Permission Sets and/or Custom Permissions to determine its behaviour. For example, if the action updates a record and a Validation Rule should should not be fired, a check for a Custom Permission could be added. In this case, a non-system user account (aka Service Account) is needed that can have the needed permission assigned.

## Samples

Here are some samples for the use of the framework. You can find all of these in the [RFLIB Demo Project.](https://github.com/j-fischer/rflib-demo).

### Sample Configuration

```xml
<?xml version="1.0" encoding="UTF-8"?>
<CustomMetadata xmlns="http://soap.sforce.com/2006/04/metadata" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
    <label>rflib_ImportDataActionHandler</label>
    <protected>false</protected>
    <values>
        <field>Action_Name__c</field>
        <value xsi:type="xsd:string">AsyncDataImport</value>
    </values>
    <values>
        <field>Active__c</field>
        <value xsi:type="xsd:boolean">true</value>
    </values>
    <values>
        <field>Class_Name__c</field>
        <value xsi:type="xsd:string">rflib_ImportDataActionHandler</value>
    </values>
    <values>
        <field>Order__c</field>
        <value xsi:type="xsd:double">1.0</value>
    </values>
</CustomMetadata>
```

### Sample Handler

```apex
public class rflib_ImportDataActionHandler implements rflib_RetryableActionHandler {

    private static final rflib_Logger LOGGER = rflib_LoggerUtil.getFactory().createLogger('rflib_ImportDataActionHandler');

    public void execute(List<rflib_RetryableAction> actions) {
        LOGGER.info('Executing import action.');
        try {
            LOGGER.info('importSampleData()');

            LOGGER.info('Deleting Bot_Command__c records');
            delete [SELECT Id from Bot_Command__c];

            LOGGER.info('Deleting Property_Favorite__c records');
            delete [SELECT Id from Property_Favorite__c];
            
            LOGGER.info('Deleting Property__c records');
            delete [SELECT Id from Property__c];
            
            LOGGER.info('Deleting Broker__c records');
            delete [SELECT Id from Broker__c];
            
            LOGGER.info('Importing Bot commands');
            StaticResource botCommandsResource = [SELECT Id, Body from StaticResource WHERE Name = 'botCommands'];
            String botCommandsJSON = botCommandsResource.body.toString();
            List<Bot_Command__c> botCommands = (List<Bot_Command__c>) JSON.deserialize(botCommandsJSON, List<Bot_Command__c>.class);
            insert botCommands;
            
            LOGGER.info('Importing brokers');
            StaticResource brokersResource = [SELECT Id, Body from StaticResource WHERE Name = 'brokers'];
            String brokersJSON = brokersResource.body.toString();
            List<Broker__c> brokers = (List<Broker__c>) JSON.deserialize(brokersJSON, List<Broker__c>.class);
            insert brokers;
            
            LOGGER.info('Importing properties');
            StaticResource propertiesResource = [SELECT Id, Body from StaticResource WHERE Name = 'properties'];
            String propertiesJSON = propertiesResource.body.toString();
            List<Property__c> properties = (List<Property__c>) JSON.deserialize(propertiesJSON, List<Property__c>.class);
            insert properties;
        } catch (Exception ex) {
            LOGGER.fatal('Failed to import sample data: ', ex);
            throw ex;
        }        
    }
}
```