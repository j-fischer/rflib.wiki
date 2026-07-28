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

> **Breaking change:** As of RFLIB-TF 4.0.0, `rflib_RetryableActionHandler.execute()` receives a `List<rflib_RetryableAction>` instead of a `List<rflib_Retryable_Action__e>`. If you already have handlers in an org, the code change below is only half the work — the package upgrade itself will fail unless you follow the deployment sequence in [Upgrading to RFLIB-TF 4.0.0](#upgrading-to-rflib-tf-400).

Because handlers can now receive either event type, RFLIB introduces `rflib_RetryableAction`, a read-only data object that wraps either Platform Event and exposes a single, event-agnostic API:

* `Action`, `Record_ID`, `Additional_Record_ID`, `Additional_Details` — the custom fields, named after their field API names but **without** the `__c` suffix (Apex does not allow consecutive underscores in identifiers).
* `ReplayId`, `EventUuid` — the standard Platform Event fields.
* `event` — the raw underlying `SObject` (either `rflib_Retryable_Action__e` or `rflib_Retryable_Action_After_Commit__e`), in case a handler needs to branch on the concrete event type.

To migrate an existing handler, update the `execute()` signature and drop the `__c` suffix from field access:

```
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

> ### ⚠️ The upgrade cannot be done in a single step
>
> If your org already has classes implementing `rflib_RetryableActionHandler`, you cannot simply install RFLIB-TF 4.0.0, and you cannot simply update your code first either:
>
> - **Upgrading first fails.** Installing a package compiles all Apex in the org. Your existing handler no longer satisfies the changed interface, so the install fails on a dependent-class compile error and rolls back.
> - **Updating the code first fails.** `rflib_RetryableAction` does not exist in the org until RFLIB-TF 4.0.0 is installed, so a handler using the new signature will not compile.
>
> The way out is to **temporarily remove the compile-time dependency**: unimplement the interface, upgrade the package, then re-implement it against the new signature. Plan this as a maintenance window.
>
> **Do not** work around this by creating your own placeholder class named `rflib_RetryableAction`. RFLIB is an unlocked package **without a namespace**, so a subscriber-owned class of that name collides with the package's own class and the install will fail.

### Before you start

**1. Upgrade the packages RFLIB-TF depends on, in this order.** RFLIB-TF 4.0.0 also raised its dependency floors, so this is a multi-package release:

| Order | Package | Minimum version required by RFLIB-TF 4.0.0 |
|-------|---------|--------------------------------------------|
| 1 | RFLIB | `10.0.0` |
| 2 | RFLIB-FS | `4.0.0` |
| 3 | RFLIB-TF | `4.0.0` |

Note that the RFLIB `11.x` line carries its own breaking changes — see the [CHANGELOG](https://github.com/j-fischer/rflib/blob/master/CHANGELOG.md) and, if you still use the Salesforce Functions logger, [Getting Started with Salesforce Functions](Getting-Started-with-Salesforce-Functions).

**2. Inventory everything that depends on the changed types:**

```bash
grep -rn "rflib_RetryableActionHandler\|rflib_Retryable_Action__e\|RetryableActionManager.dispatch" force-app/
```

Look for handler classes, Apex tests that call `execute()` directly, test mocks that implement the interface, and any code calling `rflib_RetryableActionManager.dispatch(...)`.

**3. Rehearse the full sequence in a sandbox** that matches your production package versions. This is the step that actually removes the risk.

### Step 1: Quiesce the actions

Stop the publishers of your Retryable Action events and let the event bus drain, then set `Active__c` to `false` on the `rflib_Retryable_Action_Config__mdt` records for the handlers you are migrating.

> **Stopping the handlers does not queue the actions — it discards them.** When no active handler is configured for an action (or when the `rflib_Disable_All_Retryable_Actions` feature switch is on), the trigger still consumes the event and completes without an error. Nothing is retried and nothing is replayed. Any action published during the migration window is lost, so the publishers must genuinely be stopped, not just the handlers disabled.

Deactivating the configuration **before** Step 2 also matters for a second reason: it stops the framework from instantiating and casting a class that no longer implements the interface.

### Step 2: Remove the interface from your handlers

Deploy your handler classes with the `implements` clause removed. Keep the class and its method body — do not delete the class, as a destructive deploy is slower and harder to reverse.

```apex
// Deploy this temporarily, before the package upgrade
public class AccountSyncHandler {                       // 'implements rflib_RetryableActionHandler' removed

    public void execute(List<rflib_Retryable_Action__e> actions) {   // body unchanged
        ...
    }
}
```

Do the same for any Apex test mocks that implement the interface. After this deploy, nothing in the org references `rflib_RetryableActionHandler` and the package upgrade can compile.

### Step 3: Install the packages

```bash
sf package install --package <RFLIB_package_version_id> -w 20 -o <your_org_alias>
sf package install --package <RFLIB-FS_package_version_id> -w 20 -o <your_org_alias>
sf package install --package <RFLIB-TF_package_version_id> -w 20 -o <your_org_alias>
```

### Step 4: Migrate the handlers

Re-add the `implements` clause with the new signature, as shown in [The `rflib_RetryableAction` Wrapper](#the-rflib_retryableaction-wrapper) above.

Unit tests migrate cleanly because `rflib_RetryableAction` has a public constructor that takes either event type:

```apex
@IsTest
static void testExecute() {
    List<rflib_RetryableAction> actions = new List<rflib_RetryableAction> {
        new rflib_RetryableAction(new rflib_Retryable_Action__e(
            Action__c = 'AsyncDataImport',
            Record_ID__c = someRecordId
        ))
    };

    new AccountSyncHandler().execute(actions);
    ...
}
```

### Step 5: Reactivate and verify

Set `Active__c` back to `true` on the configuration records, re-enable your publishers, and verify an end-to-end action execution before closing the window.

### Step 6: Adopt `Publish After Commit` (optional, and as a separate release)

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

Keep this step in its own release. Steps 1–5 are high-risk but behavior-neutral; the switch to after-commit publishing is low-risk but changes delivery timing. Separating them keeps a failure unambiguous.

### Other API changes in 4.0.0

`rflib_RetryableActionManager.dispatch()` changed as well, which affects code that invokes actions directly:

* `dispatch(Map<String, List<rflib_Retryable_Action__e>>)` is now `dispatch(Map<String, List<rflib_RetryableAction>>)`. Apex generics are not covariant for `Map`, so these call sites **must** be updated as part of Step 4.
* `dispatch(List<rflib_Retryable_Action__e>)` is now `dispatch(List<SObject>)`. Existing call sites keep compiling, because Apex allows a `List` of a concrete SObject type where a `List<SObject>` is expected.

## Consideration and Best Practices

Consider the following when designing your Retryable Actions and handlers:

* Salesforce expects the entire batch of Platform Events to fail and be retried, not just a single record. This means that operations for one event record can succeed before failing for the second record. However, in this situation, both records would be sent back for a retry at a later point. This means that **all processes attached to a Retryable Action MUST be idempotent**. This is especially important for web services, where the idempotency should be defined in the contract of the endpoint. 

* It is also recommended that each Action should only have a single handler. If more activities are needed in response to an event, it is recommended to consider the creation of multiple actions and handlers, so that the functionality is as much decoupled as possible. 

* Consider using the [Platform Event Subscriber Configuration](https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_platformeventsubscriberconfig.htm) to set a maximum batch size for Retryable Actions, or to assign a specific Salesforce user account for the execution. The user account can be important if there is business logic in your org looking for specific Permission Sets and/or Custom Permissions to determine its behaviour. For example, if the action updates a record and a Validation Rule should should not be fired, a check for a Custom Permission could be added. In this case, a non-system user account (aka Service Account) is needed that can have the needed permission assigned.

## Samples

Here are some samples for the use of the framework. You can find all of these in the [RFLIB Demo Project.](https://github.com/j-fischer/rflib-demo).

### Sample Configuration

```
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

```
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