## Overview

The RFLIB Plugin for Salesforce CLI accelerates the adoption of the RFLIB logging library by automating the instrumentation of logging statements into your Salesforce codebase. This plugin eliminates manual effort, promotes consistency, and ensures comprehensive logging coverage across your Apex classes, Lightning Web Components (LWC), Aura components, and Flows.

Beyond instrumentation, the plugin gives you a command-line view into a running org: read RFLIB logs and application events, tune logger settings, troubleshoot user permissions and record access, and keep the RFLIB packages up to date.

## Why Use the Plugin?

Effective logging is crucial for monitoring and debugging applications, especially in dynamic Salesforce environments. However, implementing a robust logging framework like RFLIB can be challenging due to the repetitive nature of integrating logging statements. The RFLIB plugin addresses this challenge by automating the process. It:

- Saves time and reduces errors during logging integration.
- Standardizes logging practices across different components.
- Supports seamless integration with RFLIB's powerful features, such as log aggregation, masking, and dashboards.
- Encourages faster adoption of the RFLIB framework by developers.
- Answers common support questions ("why can't this user see this field?", "who has Modify All Data?") without clicking through Setup.

## Key Features

- **Automatic Instrumentation**:
  - Adds logging statements for method entry, parameter values, error handling, and condition blocks.
  - Automatically integrates with RFLIB's logger initialization.
- **Component Support**:
  - Apex classes, including test classes.
  - Lightning Web Components (LWC).
  - Aura components.
  - Flows, including error logging on fault paths.
- **Customizable Behavior**:
  - Includes options to skip certain structures like `if/else` blocks or `catch` blocks.
  - Excludes files by glob pattern and skips files that already use RFLIB.
  - Formats code using Prettier for consistent style.
- **Preview Changes**:
  - Supports dry-run mode to preview modifications before applying them.
- **Debug Commands**:
  - Inspect application events and log archives directly from the CLI.
  - Query and tune logger settings on the fly.
  - Ideal for use as a tool surface for LLM agents during debugging sessions.
- **Permission Troubleshooting**:
  - Check whether a user has a specific object, field, Apex, custom, or system permission, and which profile, permission set, or permission set group grants it.
  - Find every user who has a permission, compare the permissions of two users, and check a user's access to specific records, including sharing.
- **Package Upgrades**:
  - Compare the RFLIB packages installed in an org with the latest released versions and upgrade them.

## Installation

The plugin requires the [Salesforce CLI](https://developer.salesforce.com/tools/salesforcecli) and Node.js 22 or later. To install the plugin, run:

```bash
sf plugins install rflib-plugin
```

To update an installed plugin to the latest version, run:

```bash
sf plugins update
```

Check the installed version with `sf plugins`. For detailed installation steps, see the [README file](https://github.com/j-fischer/rflib-plugin#readme).

## Commands at a Glance

| Command | Purpose | Needs an org |
| --- | --- | --- |
| [`sf rflib logging apex instrument`](#apex-instrumentation) | Add logging to Apex classes | No |
| [`sf rflib logging lwc instrument`](#lwc-instrumentation) | Add logging to Lightning Web Components | No |
| [`sf rflib logging aura instrument`](#aura-instrumentation) | Add logging to Aura components | No |
| [`sf rflib logging flow instrument`](#flow-instrumentation) | Add logging actions to Flows | Yes, to check the RFLIB version |
| [`sf rflib debug applicationevents get`](#sf-rflib-debug-applicationevents-get) | Read RFLIB application events | Yes |
| [`sf rflib debug logarchives get`](#sf-rflib-debug-logarchives-get) | Read archived RFLIB logs | Yes |
| [`sf rflib debug loggersettings get`](#sf-rflib-debug-loggersettings-get) | Read logger settings | Yes |
| [`sf rflib debug loggersettings update`](#sf-rflib-debug-loggersettings-update) | Create or change a logger setting | Yes |
| [`sf rflib debug userpermissions get`](#sf-rflib-debug-userpermissions-get) | List a user's permissions | Yes |
| [`sf rflib debug userpermissions check`](#sf-rflib-debug-userpermissions-check) | Check one permission of a user | Yes |
| [`sf rflib debug userpermissions whohas`](#sf-rflib-debug-userpermissions-whohas) | Find the users who have a permission | Yes |
| [`sf rflib debug userpermissions compare`](#sf-rflib-debug-userpermissions-compare) | Compare the permissions of two users | Yes |
| [`sf rflib debug recordaccess get`](#sf-rflib-debug-recordaccess-get) | Check a user's access to specific records | Yes |
| [`sf rflib packages upgrade`](#sf-rflib-packages-upgrade) | Upgrade the RFLIB packages in an org | Yes |

Every command supports `--help` for the full description of its options, and `--json` for machine-readable output.

## Commands

The instrumentation commands only change files in your local project. Review the changes, for example with `git diff`, run your tests, and deploy them as usual. Use `--dryrun` first to see which files would change.

### Apex Instrumentation

Analyze and instrument Apex classes with RFLIB logging statements.

```bash
sf rflib logging apex instrument --sourcepath <directory> [--dryrun] [--prettier] [--no-if] [--no-catch] [--skip-instrumented]
```

The command:

- Adds a class-level `rflib_Logger` if the class doesn't have one yet.
- Logs the entry of every method, including its parameter values.
- Logs the condition of `if` and `else` blocks, unless `--no-if` is set.
- Adds an `ERROR` log to `catch` blocks, unless `--no-catch` is set.
- In test classes (`@isTest`), adds `rflib_TestUtil.prepareLoggerForUnitTests();` to the `@TestSetup` method, so the logging framework doesn't cause test failures.

#### Command Options

- `--sourcepath (-s)`: Directory containing Apex classes to instrument
- `--dryrun (-d)`: Preview changes without modifying files
- `--prettier (-p)`: Format modified files using Prettier with `prettier-plugin-apex`
- `--no-if`: Do not add log statements inside `if` and `else` blocks
- `--no-catch`: Do not add error log statements inside `catch` blocks
- `--skip-instrumented`: Do not instrument classes that already reference `rflib_Logger`
- `--verbose (-v)`: Print paths of the files that would be modified (useful with `--dryrun`)
- `--exclude (-e)`: Exclude files or directories based on a glob pattern, e.g. `"**/Generated_*.cls"`
- `--concurrency (-c)`: Maximum number of files processed at the same time (default 10). Lower it in very large codebases to limit memory usage

### LWC Instrumentation

Instrument JavaScript files in Lightning Web Components.

```bash
sf rflib logging lwc instrument --sourcepath <directory> [--dryrun] [--prettier] [--no-if] [--skip-instrumented]
```

The command adds the `import { createLogger } from 'c/rflibLogger'` statement and a `const logger = createLogger('ComponentName')` initialization where they are missing, then:

- Logs the entry of every method, including its parameter values.
- Adds error logging to `try/catch` blocks and Promise `catch` handlers.
- Logs the condition of `if` and `else` blocks, unless `--no-if` is set.
- Replaces `console.log` and similar calls with the RFLIB logger.

Files in `aura` directories are skipped.

#### Command Options

- `--sourcepath (-s)`: Directory containing LWC components to instrument
- `--dryrun (-d)`: Preview changes without modifying files
- `--prettier (-p)`: Format modified files using Prettier
- `--no-if`: Do not add log statements inside `if` and `else` blocks
- `--skip-instrumented`: Do not instrument files that already import the RFLIB logger
- `--verbose (-v)`: Print paths of the files that would be modified (useful with `--dryrun`)
- `--exclude (-e)`: Exclude files or directories based on a glob pattern, e.g. `"**/Generated_*.js"`
- `--concurrency (-c)`: Maximum number of files processed at the same time (default 10)

### Aura Instrumentation

Add logging to Aura components' controllers, helpers, and renderers.

```bash
sf rflib logging aura instrument --sourcepath <directory> [--dryrun] [--prettier] [--no-if] [--skip-instrumented]
```

The command adds the `<c:rflibLoggerCmp>` component to each `.cmp` file that doesn't have it yet, and instruments the controller, helper, and renderer files:

- Logs the entry of every method, including its parameter values, using a logger retrieved with `component.find()`.
- Adds error logging to `try/catch` blocks and Promise `catch` handlers.
- Logs the condition of `if` and `else` blocks, unless `--no-if` is set.
- Replaces `console.log` and similar calls with the RFLIB logger.

#### Command Options

- `--sourcepath (-s)`: Directory containing Aura components to instrument
- `--dryrun (-d)`: Preview changes without modifying files
- `--prettier (-p)`: Format modified files using Prettier
- `--no-if`: Do not add log statements inside `if` and `else` blocks
- `--skip-instrumented`: Do not instrument components that already contain the RFLIB logger component
- `--verbose (-v)`: Print paths of the files that would be modified (useful with `--dryrun`)
- `--exclude (-e)`: Exclude files or directories based on a glob pattern, e.g. `"**/Generated_*.cmp"`
- `--concurrency (-c)`: Maximum number of files processed at the same time (default 10)

### Flow Instrumentation

Add RFLIB `Log Message` actions to Flows and Auto-Launched Flows.

```bash
sf rflib logging flow instrument --target-org <org> --sourcepath <directory> [--dryrun] [--skip-instrumented] [--skip-fault-paths]
```

The command adds:

- A log at the start of the Flow.
- A log for each decision outcome, so you can see which branch was taken.
- An `ERROR` log on the fault path of every element that can fail: Actions, Apex Plugins, Create, Delete, Get and Update Records, and Waits. The message names the failing element and includes `{!$Flow.FaultMessage}`, the values the element used as input, the triggering record ID, and the Flow's input variables.
  - If the element already has a fault path, the log action is inserted as its first step and the existing path continues as before.
  - If the element has no fault path, one is created that logs the error and then stops the Flow with the `Terminate Transaction` option of the `Log Message` action. The Flow still fails, rolls back, and shows the error just like an unhandled fault, so its behavior does not change. See [Logging and Stopping a Flow on a Fault Path](Getting-Started-with-Logging#logging-and-stopping-a-flow-on-a-fault-path).

It also switches every instrumented Flow to auto-layout and keeps its original `processType`.

#### Command Options

- `--target-org (-o)`: Username or alias of the org the Flows will be deployed to. Its RFLIB version decides whether fault paths are instrumented, see below *(required)*
- `--sourcepath (-s)`: Directory containing Flow files to instrument
- `--dryrun (-d)`: Preview changes without modifying files
- `--skip-instrumented`: Do not instrument files where RFLIB logging is already present
- `--skip-fault-paths`: Do not add error logging to fault paths or create fault paths for elements without one, regardless of the RFLIB version in the target org
- `--verbose (-v)`: Print paths of the files that would be modified (useful with `--dryrun`)
- `--exclude (-e)`: Exclude files or directories from instrumentation based on a glob pattern
- `--concurrency (-c)`: Maximum number of files processed at the same time (default 10)

#### Why `--target-org` Is Required

The `Terminate Transaction` option was added in **RFLIB 11.4.0**, so a Flow that uses it fails to deploy to an org running an older RFLIB version. To avoid producing Flows that won't deploy, the command checks the RFLIB version of the target org before it changes any files. It uses the installed RFLIB package or, if RFLIB was deployed as unpackaged source (as in a development org or scratch org), the `RFLIB_Version` custom label that RFLIB ships with its source:

- **RFLIB 11.4.0 or later:** fault paths are instrumented.
- **An older RFLIB version, RFLIB not found, or the version can't be determined:** fault paths are skipped and a warning is shown. Start and decision logging are still added. Upgrade an installed package, for example with [`sf rflib packages upgrade`](#sf-rflib-packages-upgrade), or deploy a newer RFLIB version if RFLIB was deployed as source, and run the command again.

The check is a read-only Tooling API query of the org's installed packages (`InstalledSubscriberPackage`), followed by a query of the `RFLIB_Version` custom label (`ExternalString`) if RFLIB is not installed as a package. The command doesn't change or deploy anything in the org; it only edits the Flow files under `--sourcepath`. Pass the org you'll deploy the instrumented Flows to. The flag is required even with `--skip-fault-paths`, although the org isn't queried in that case.

Fault path instrumentation requires plugin version 0.21.0 or later. Detecting RFLIB deployed as source requires plugin version 0.21.10 or later; older versions skip the fault paths in such orgs.

## RFLIB Debug Commands

These commands query and tune RFLIB-instrumented data directly via the Salesforce REST API. The only prerequisite is that the [RFLIB](https://github.com/j-fischer/rflib) package is installed in the target org and the running user is assigned the `rflib_Ops_Center_Access` permission set (or has equivalent read access to `rflib_Logs_Archive__b`, `rflib_Application_Event__c`, and `rflib_Logger_Settings__c`, plus update access on Logger Settings to use the `update` command).

These commands are designed to be invoked by an LLM agent (via a Claude skill or equivalent) to drive a debugging session: trigger code in the org, then read the resulting logs and adjust verbosity as needed.

### A Typical Debugging Session

1. Raise the log level for the user who reproduces the issue, so the archive captures more detail:
   ```bash
   sf rflib debug loggersettings update --target-org myOrg --setup-owner-id 0057000000XXXXXX --field-name Log_Event_Reporting_Level__c --field-value DEBUG
   ```
2. Reproduce the issue in the org.
3. Read the logs and application events of that time range:
   ```bash
   sf rflib debug logarchives get --target-org myOrg --start-date 2024-05-01T14:00:00Z
   sf rflib debug applicationevents get --target-org myOrg --start-date 2024-05-01T14:00:00Z
   ```
4. If the logs point to missing access, use the [permission troubleshooting commands](#permission-troubleshooting-commands) below.
5. Reset the log level when you are done, to avoid filling the log archive:
   ```bash
   sf rflib debug loggersettings update --target-org myOrg --setup-owner-id 0057000000XXXXXX --field-name Log_Event_Reporting_Level__c --field-value WARN
   ```

See [Logger Settings](Logger-Settings) for the meaning of each setting and [Log Archive](Log-Archive) for how logs are archived.

### `sf rflib debug applicationevents get`

Query RFLIB Application Events from a Salesforce org.

```bash
# Get all recent application events
sf rflib debug applicationevents get --target-org myOrg

# Filter by event name with wildcard
sf rflib debug applicationevents get --target-org myOrg --event-name "order-%"

# Filter by date range
sf rflib debug applicationevents get --target-org myOrg --start-date 2024-01-01T00:00:00Z --end-date 2024-12-31T23:59:59Z

# Filter by related record and limit results
sf rflib debug applicationevents get --target-org myOrg --related-record-id 001abc --record-limit 50
```

#### Command Options

- `--target-org (-o)`: Username or alias of the target org *(required)*
- `--event-name (-e)`: Filter by Event_Name__c. Use `%` as a wildcard
- `--start-date (-s)`: Filter events on or after this ISO 8601 datetime
- `--end-date (-d)`: Filter events on or before this ISO 8601 datetime
- `--related-record-id (-r)`: Filter by Related_Record_ID__c (exact match)
- `--record-limit (-l)`: Maximum number of records to return (default 200, max 2000)

---

### `sf rflib debug logarchives get`

Query RFLIB log archives from the `rflib_Logs_Archive__b` big object.

```bash
# Get log archives from the last 24 hours
sf rflib debug logarchives get --target-org myOrg

# Get archives for a specific date range
sf rflib debug logarchives get --target-org myOrg --start-date 2024-01-01T00:00:00Z --end-date 2024-01-02T00:00:00Z
```

#### Command Options

- `--target-org (-o)`: Username or alias of the target org *(required)*
- `--start-date (-s)`: Start of date range in ISO 8601 format (defaults to 24 hours ago)
- `--end-date (-d)`: End of date range in ISO 8601 format (defaults to now)

---

### `sf rflib debug loggersettings get`

Read all RFLIB Logger Settings from the target org.

```bash
sf rflib debug loggersettings get --target-org myOrg
```

#### Command Options

- `--target-org (-o)`: Username or alias of the target org *(required)*

---

### `sf rflib debug loggersettings update`

Create or update an RFLIB Logger Setting in the target org. 

```bash
# Update an existing setting record
sf rflib debug loggersettings update --target-org myOrg --record-id a01abc --field-name Log_Event_Reporting_Level__c --field-value WARN

# Create a new setting or update if one already exists for the SetupOwnerId
sf rflib debug loggersettings update --target-org myOrg --setup-owner-id 00D000000000001 --field-name Log_Event_Reporting_Level__c --field-value WARN
```

#### Command Options

- `--target-org (-o)`: Username or alias of the target org *(required)*
- `--field-name (-f)`: API name of the field to update, e.g. `Log_Event_Reporting_Level__c` *(required)*
- `--field-value (-v)`: New value for the field (e.g. TRACE, DEBUG, INFO, WARN, ERROR, FATAL, NONE) *(required)*
- `--record-id (-r)`: ID of an existing `rflib_Logger_Settings__c` record to update
- `--setup-owner-id (-s)`: Org ID, Profile ID, or User ID. Used to update an existing record for the owner, or create a new one if it doesn't exist.

## Permission Troubleshooting Commands

These commands answer the questions that come up when a user can't see a field, run an Apex class, or open a record. They only read standard setup objects, so **the RFLIB package doesn't need to be installed** in the org. The running user needs the View Setup and Configuration permission.

All of them combine the user's profile, permission sets, and permission set groups, the same way Salesforce does:

- A field is only accessible when the user also has the matching permission on its object. View All Fields on the object grants Read on all of its fields.
- Fields without field-level security, such as `Id` or `Name`, follow the object permission. Formula and auto-number fields can't be edited.
- Permission set groups are evaluated with their effective permissions, so muted permissions are taken into account.
- Access to Apex classes and Visualforce pages includes access granted by the Author Apex and Customize Application system permissions.

Except for `recordaccess get`, the commands check permissions, not sharing.

| Question | Command |
| --- | --- |
| Can Jane edit `Account.AnnualRevenue`, and what grants it? | `userpermissions check` |
| Who has Modify All Data? | `userpermissions whohas` |
| Why does it work for Bob but not for Jane? | `userpermissions compare` |
| What can Jane access overall? | `userpermissions get --effective` |
| Jane has the permission, so why can't she open this record? | `recordaccess get` |

For browsing permissions in the org itself, see the [Ops Center Permissions Explorer](Ops-Center-Permissions-Explorer).

### `sf rflib debug userpermissions get`

Check Salesforce user permissions (FLS, OLS, Apex access) aggregated across profile, permission sets, and permission set groups.

```bash
# Check all permissions for a user
sf rflib debug userpermissions get --target-org myOrg --user-id 0057000000XXXXXX --permission-type ALL

# Check FLS for a specific SObject
sf rflib debug userpermissions get --target-org myOrg --user-id 0057000000XXXXXX --permission-type FLS --sobject-type Account

# Check Apex class/page access
sf rflib debug userpermissions get --target-org myOrg --user-id 0057000000XXXXXX --permission-type APEX

# Get the combined permissions of a user, including custom and system permissions
sf rflib debug userpermissions get --target-org myOrg --user-id jane@example.com --permission-type ALL --effective
```

By default, the command returns the raw permission records of each profile, permission set, and permission set group. With `--effective`, it merges them into the user's combined permissions instead:

```json
{
  "objects": { "Account": ["read", "create", "edit", "delete"] },
  "fields": { "Account.AnnualRevenue": ["read", "edit"] },
  "apexClasses": ["OrderController", "rflib__Logger"],
  "apexPages": [],
  "customPermissions": ["Approve_Discounts"],
  "systemPermissions": ["ApiEnabled", "ViewSetup"]
}
```

Field access is only listed where the user also has that access on the object. Fields without field-level security aren't listed because they follow the object permission. Custom and system permissions are only included for `--permission-type ALL`. With `--effective`, `--user-id` also accepts a username.

#### Command Options

- `--target-org (-o)`: Username or alias of the target org *(required)*
- `--user-id (-u)`: Salesforce User ID (15 or 18 character); with `--effective`, also a username *(required)*
- `--permission-type (-t)`: Type of permissions: `FLS`, `OLS`, `APEX`, or `ALL` *(required)*
- `--sobject-type (-b)`: Optional SObject API name to filter FLS or OLS results (e.g. `Account`)
- `--effective (-e)`: Return the combined permissions instead of the raw permission records *(plugin 0.23.0 or later)*

---

### `sf rflib debug userpermissions check`

Check whether a user has one specific permission, and which profile, permission sets, and permission set groups grant it. Where `userpermissions get` returns the raw permission records, `check` answers a single question with a verdict, which makes it a good fit for scripts and AI agents.

```bash
# Can the user edit a field?
sf rflib debug userpermissions check --target-org myOrg --user jane@example.com --field Account.AnnualRevenue --access edit

# Can the user delete Opportunity records?
sf rflib debug userpermissions check --target-org myOrg --user 0057000000XXXXXX --object Opportunity --access delete

# Apex class, Visualforce page, custom permission, and system permission access
sf rflib debug userpermissions check --target-org myOrg --user jane@example.com --apex-class OrderController
sf rflib debug userpermissions check --target-org myOrg --user jane@example.com --apex-page OrderPage
sf rflib debug userpermissions check --target-org myOrg --user jane@example.com --custom-permission Approve_Discounts
sf rflib debug userpermissions check --target-org myOrg --user jane@example.com --system-permission ModifyAllData
```

Example output:

```text
NOT GRANTED: jane@example.com doesn't have Edit access on Account.AnnualRevenue.
Granted by:
  Permission Set "Sales Reports" (PermissionsEdit)
Note: The user has field-level access, but no Edit permission on Account, so the field isn't accessible.
```

With `--json`, the result contains `granted`, a one-line `summary`, the granting `sources`, and `notes`. Field checks also return `fieldPermissionGranted` and the user's Read and Edit access on the object (`objectAccess`). Inactive users are reported in the notes.

For an Apex class, Visualforce page, or custom permission that exists both in the org and in a managed package, the org's own one is checked. Use `namespace__Name` to check the managed one.

The command requires plugin version 0.22.0 or later.

#### Command Options

- `--target-org (-o)`: Username or alias of the target org *(required)*
- `--user (-u)`: User ID (15 or 18 character) or username *(required)*
- Exactly one of:
  - `--object (-b)`: Object API name, e.g. `Account`
  - `--field (-f)`: Field in the form `Object.Field`, e.g. `Account.AnnualRevenue`
  - `--apex-class`: Apex class name; use `namespace__Name` or `namespace.Name` for managed classes
  - `--apex-page`: Visualforce page name; use `namespace__Name` for managed pages
  - `--custom-permission`: Custom permission API name
  - `--system-permission`: System permission API name, e.g. `ModifyAllData`, `ViewSetup`, `ApiEnabled`
- `--access (-a)`: Access level for `--object` or `--field` (default: `read`). Objects: `read`, `create`, `edit`, `delete`, `viewall`, `modifyall`, `viewallfields`. Fields: `read`, `edit`.

---

### `sf rflib debug userpermissions whohas`

The reverse of `userpermissions check`: find the users who have a specific permission, and the profiles, permission sets, and permission set groups that grant it. Use it for access reviews and audits, or before you change a permission set, to see who is affected.

```bash
# Who can edit a field?
sf rflib debug userpermissions whohas --target-org myOrg --field Account.AnnualRevenue --access edit

# Who has Modify All Data?
sf rflib debug userpermissions whohas --target-org myOrg --system-permission ModifyAllData

# Who can access an Apex class, including inactive users?
sf rflib debug userpermissions whohas --target-org myOrg --apex-class OrderController --include-inactive
```

The same permission rules as `userpermissions check` apply. For example, a field check only includes users who also have the matching access on the object, and an Apex class check includes users with Author Apex. The result lists:

- The granting sources, with the number of matching users for each. Sources that grant the access but have no matching users are only counted (`unassignedSourceCount`).
- The users, with the sources that give them the access. The total is always returned in `userCount`, even when the list is cut off at `--user-limit`.

The command requires plugin version 0.23.0 or later.

#### Command Options

- `--target-org (-o)`: Username or alias of the target org *(required)*
- Exactly one of `--object (-b)`, `--field (-f)`, `--apex-class`, `--apex-page`, `--custom-permission`, or `--system-permission`, as for `userpermissions check`
- `--access (-a)`: Access level for `--object` or `--field` (default: `read`)
- `--include-inactive`: Include inactive users (default: only active users)
- `--user-limit (-l)`: Maximum number of users to return, 1–2000 (default: 200)

---

### `sf rflib debug userpermissions compare`

Compare the permissions of two users and show only the differences, for example to find out why something works for one user but not for another.

```bash
# Compare all permissions
sf rflib debug userpermissions compare --target-org myOrg --user jane@example.com --other-user bob@example.com

# Compare object and field access on Account
sf rflib debug userpermissions compare --target-org myOrg --user jane@example.com --other-user bob@example.com --permission-type FLS --sobject-type Account
```

Example output:

```text
Comparing jane@example.com with bob@example.com
Objects:
  Account: only bob@example.com has delete, viewall
Fields:
  Account.AnnualRevenue: only bob@example.com has edit
System permissions:
  only bob@example.com has ModifyAllData
```

The comparison uses the same combined permissions as `userpermissions get --effective`. In large orgs, use `--sobject-type` to keep the field comparison below the query row limit; the result reports when a query hit the limit.

The command requires plugin version 0.23.0 or later.

#### Command Options

- `--target-org (-o)`: Username or alias of the target org *(required)*
- `--user (-u)`: User ID or username of the first user *(required)*
- `--other-user (-w)`: User ID or username of the second user *(required)*
- `--permission-type (-t)`: `FLS`, `OLS`, `APEX`, or `ALL` (default: `ALL`, which also compares custom and system permissions)
- `--sobject-type (-b)`: Optional SObject API name to limit the object and field comparison to

---

### `sf rflib debug recordaccess get`

Check a user's access to specific records, including sharing (org-wide defaults, role hierarchy, sharing rules, teams, and manual shares), with `UserRecordAccess`.

```bash
sf rflib debug recordaccess get --target-org myOrg --user jane@example.com --record-id 001XXXXXXXXXXXXXXX --record-id 006XXXXXXXXXXXXXXX
```

For each record, the result contains the read, edit, delete, transfer, and full access flags, the highest access level, and the user's object permissions on the record's object. The notes tell apart missing object permissions from missing sharing, for example:

```text
001XXXXXXXXXXXXXXX: The user has Read on Account, but sharing doesn't give them access to this record. Check the org-wide default, role hierarchy, sharing rules, teams, and manual shares.
```

The command requires plugin version 0.23.0 or later.

#### Command Options

- `--target-org (-o)`: Username or alias of the target org *(required)*
- `--user (-u)`: User ID or username *(required)*
- `--record-id (-r)`: ID of a record to check; specify up to 200 times *(required)*

### Example: Why Can't Jane Edit This Field?

1. Check the permission and what grants it:
   ```bash
   sf rflib debug userpermissions check --target-org myOrg --user jane@example.com --field Account.AnnualRevenue --access edit
   ```
   The notes tell you whether field-level security or the object permission is missing.
2. If a colleague can edit the field, compare the two users to find the permission set that makes the difference:
   ```bash
   sf rflib debug userpermissions compare --target-org myOrg --user jane@example.com --other-user bob@example.com --permission-type FLS --sobject-type Account
   ```
3. If Jane has the permissions but still can't edit a specific record, check the sharing:
   ```bash
   sf rflib debug recordaccess get --target-org myOrg --user jane@example.com --record-id 001XXXXXXXXXXXXXXX
   ```

## RFLIB Package Commands

### `sf rflib packages upgrade`

Compares the RFLIB packages installed in the target org (RFLIB, RFLIB-FS, RFLIB-TF, RFLIB-PHAROS) with the latest released versions and upgrades them.

```bash
# Check the installed packages and choose which upgrades to install
sf rflib packages upgrade --target-org myOrg

# Only report the available upgrades
sf rflib packages upgrade --target-org myOrg --dryrun

# Install all available upgrades without prompting, waiting up to 60 minutes per installation
sf rflib packages upgrade --target-org myOrg --no-prompt --wait 60
```

The command first prints a table with the installed version, the latest released version, and the status of each installed package. It then works through the packages in dependency order (RFLIB, RFLIB-FS, RFLIB-TF, RFLIB-PHAROS):

- **Where to find the latest versions:** the versions of each package are read from the `packageAliases` in the RFLIB repository's [`sfdx-project.json`](https://github.com/j-fischer/rflib/blob/master/sfdx-project.json) every time the command runs, so the plugin doesn't need an update when a new RFLIB version is released.
- **Recognizing installed packages:** an installed package is matched by its package version ID first, and otherwise by name. Names are compared ignoring case and treating hyphens, underscores, and spaces alike, because the name an org reports doesn't always match the alias in `sfdx-project.json`; for example, RFLIB-TF is installed as `RFLIB_TF`. Plugin versions before 0.21.10 reported RFLIB-TF as not installed in that case.
- **Only released versions:** a version is listed in `sfdx-project.json` as soon as it is created, before it is promoted to a released version. The command therefore asks Salesforce for the release state of each version, newest first, with a read-only Tooling API query of `SubscriberPackageVersion.ReleaseState` in the target org, and only offers the newest released version. Newer versions that aren't released yet are skipped and reported, for example `RFLIB: skipped version(s) 11.5.0-1 because they aren't released yet. The latest released version is 11.4.0-1.` A package without any released version gets the status *No released version* and is not upgraded. If the release state can't be checked, the command stops before installing anything.
- **Prompts:** for each package with a newer version, the command asks whether to install it. A prompt left unanswered for five minutes counts as no.
- **Installation:** upgrades are installed one at a time by package version ID, with the same defaults as `sf package install`: all Apex in the org is compiled, name conflicts block the install, and new components are accessible to admins only.
- **Failures:** if an installation fails, or is still running when the `--wait` time elapses, the remaining upgrades are skipped because they may depend on it. An installation that timed out continues in the org; check it with `sf package install report` and the reported request ID.
- **Packages that aren't installed:** only reported, together with their latest version and package ID. The command never installs a package that isn't already present. RFLIB deployed as unpackaged source is not upgraded either; deploy the new source instead.

The running user needs permission to install packages in the target org.

> **⚠️ Read the [CHANGELOG](https://github.com/j-fischer/rflib/blob/master/CHANGELOG.md) before upgrading.** The command upgrades straight to the latest version and does not check for breaking changes between the installed and the latest version. Because every installation compiles all Apex in the org, code that doesn't match a changed RFLIB interface blocks the install. For example, upgrading RFLIB-TF to 4.0.0 requires the phased deployment described in [Upgrading to RFLIB-TF 4.0.0](Getting-Started-with-Retryable-Actions#upgrading-to-rflib-tf-400). Run the command with `--dryrun` first, and try the upgrade in a sandbox before production.

#### Command Options

- `--target-org (-o)`: Username or alias of the target org *(required)*
- `--dryrun (-d)`: Report the available upgrades without installing them
- `--no-prompt (-r)`: Install all available upgrades without asking for confirmation. Use it in scripts and CI jobs. Required to install upgrades when using `--json`; with `--json` alone, the command only reports. In the JSON output, the versions skipped because they aren't released are listed in the `unreleasedVersions` property of each package
- `--wait (-w)`: Minutes to wait for each installation to complete (default 30). `0` submits the first installation request without waiting

The command requires plugin version 0.20.0 or later.

## Using the Plugin with AI Agents

Every command supports `--json`, which returns a stable, structured result instead of formatted text. Together with the verdicts and plain-language notes of the permission commands, this makes the plugin a good tool surface for AI coding agents such as Claude Code. An agent can, for example:

- Instrument a project with `--dryrun` first, show you the files it would change, and then run the command for real.
- Reproduce an issue, raise the log level with `loggersettings update`, and read the resulting `logarchives get` output.
- Answer "why can't this user see this record?" by chaining `userpermissions check`, `userpermissions compare`, and `recordaccess get`.

Only `loggersettings update` and `packages upgrade` change anything in an org, and the instrumentation commands only change local files. Everything else is read-only, so it is safe to let an agent run those commands against a sandbox or production org.

## Examples

- **Add logging to Apex classes**:
  ```bash
  sf rflib logging apex instrument --sourcepath force-app/main/default/classes
  ```
- **Add logging to Apex classes without condition logging, skipping generated classes**:
  ```bash
  sf rflib logging apex instrument --sourcepath force-app --no-if --exclude "**/Generated_*.cls"
  ```
- **Preview changes for Aura components**:
  ```bash
  sf rflib logging aura instrument --sourcepath force-app/main/default/aura --dryrun --verbose
  ```
- **Instrument and format LWC components**:
  ```bash
  sf rflib logging lwc instrument --sourcepath force-app/main/default/lwc --prettier
  ```
- **Preview Flow instrumentation for the org you deploy to**:
  ```bash
  sf rflib logging flow instrument --target-org myOrg --sourcepath force-app/main/default/flows --dryrun
  ```
- **Find out who can delete Opportunity records**:
  ```bash
  sf rflib debug userpermissions whohas --target-org myOrg --object Opportunity --access delete
  ```
- **Check which RFLIB packages in an org can be upgraded**:
  ```bash
  sf rflib packages upgrade --target-org myOrg --dryrun
  ```

## Troubleshooting

- **`Command rflib ... not found`:** the plugin isn't installed, or the command was added in a newer version. Run `sf plugins` to check the installed version and `sf plugins update` to update it. The version requirements are listed with each command.
- **Fault paths are skipped with a warning:** the target org runs an RFLIB version older than 11.4.0, or RFLIB couldn't be found. See [Why `--target-org` Is Required](#why---target-org-is-required).
- **A debug command reports that an object doesn't exist:** RFLIB isn't installed in the org, or the running user lacks access to the RFLIB objects. Assign the `rflib_Ops_Center_Access` permission set.
- **A permission command fails with insufficient access:** the running user needs the View Setup and Configuration permission.
- **The output reports that a query hit the row limit:** the org has more permission records than a query returns. Narrow the request with `--sobject-type`.

## Additional Resources

- [Getting Started with Logging](Getting-Started-with-Logging)
- [Logger Settings](Logger-Settings)
- [Log Archive](Log-Archive)
- [Ops Center Overview](Ops-Center-Overview)
- [Ops Center Permissions Explorer](Ops-Center-Permissions-Explorer)
- [Plugin CHANGELOG](https://github.com/j-fischer/rflib-plugin/blob/main/CHANGELOG.md)

## Contribute

We welcome contributions to enhance the RFLIB plugin. Visit the [GitHub repository](https://github.com/j-fischer/rflib-plugin) for more details on how to contribute.
