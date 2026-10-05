## Overview

The RFLIB Plugin for Salesforce CLI accelerates the adoption of the RFLIB logging library by automating the instrumentation of logging statements into your Salesforce codebase. This plugin eliminates manual effort, promotes consistency, and ensures comprehensive logging coverage across your Apex classes, Lightning Web Components (LWC), Aura components, and Flows.

## Why Use the Plugin?

Effective logging is crucial for monitoring and debugging applications, especially in dynamic Salesforce environments. However, implementing a robust logging framework like RFLIB can be challenging due to the repetitive nature of integrating logging statements. The RFLIB plugin addresses this challenge by automating the process. It:

- Saves time and reduces errors during logging integration.
- Standardizes logging practices across different components.
- Supports seamless integration with RFLIB's powerful features, such as log aggregation, masking, and dashboards.
- Encourages faster adoption of the RFLIB framework by developers.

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
  - Includes options to skip certain structures like `if/else` blocks.
  - Formats code using Prettier for consistent style.
- **Preview Changes**:
  - Supports dry-run mode to preview modifications before applying them.
- **Debug Commands**:
  - Inspect application events, log archives, and user permissions directly from the CLI.
  - Query and tune logger settings on the fly.
  - Ideal for use as a tool surface for LLM agents during debugging sessions.
- **Package Upgrades**:
  - Compare the RFLIB packages installed in an org with the latest versions in the RFLIB repository and upgrade them.

## Installation

To install the plugin, run:

```bash
sf plugins install rflib-plugin
```

For detailed installation steps, see the [README file](README.md).

## Commands

### Apex Instrumentation

Analyze and instrument Apex classes with RFLIB logging statements.

```bash
sf rflib logging apex instrument --sourcepath <directory> [--dryrun] [--prettier] [--no-if]
```

### LWC Instrumentation

Instrument JavaScript files in Lightning Web Components.

```bash
sf rflib logging lwc instrument --sourcepath <directory> [--dryrun] [--prettier] [--no-if]
```

### Aura Instrumentation

Add logging to Aura components' controllers, helpers, and renderers.

```bash
sf rflib logging aura instrument --sourcepath <directory> [--dryrun] [--prettier] [--no-if]
```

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

#### Why `--target-org` Is Required

The `Terminate Transaction` option was added in **RFLIB 11.4.0**, so a Flow that uses it fails to deploy to an org running an older RFLIB version. To avoid producing Flows that won't deploy, the command checks the RFLIB package installed in the target org before it changes any files:

- **RFLIB 11.4.0 or later:** fault paths are instrumented.
- **An older RFLIB version, or RFLIB deployed as unpackaged source:** fault paths are skipped and a warning is shown. Start and decision logging are still added. Upgrade RFLIB in that org, for example with [`sf rflib packages upgrade`](#sf-rflib-packages-upgrade), and run the command again.

The check is a single read-only Tooling API query of the org's installed packages. The command doesn't change or deploy anything in the org; it only edits the Flow files under `--sourcepath`. Pass the org you'll deploy the instrumented Flows to. The flag is required even with `--skip-fault-paths`, although the org isn't queried in that case.

Fault path instrumentation requires plugin version 0.21.0 or later.

## RFLIB Debug Commands

These commands query and tune RFLIB-instrumented data directly via the Salesforce REST API. The only prerequisite is that the [RFLIB](https://github.com/j-fischer/rflib) package is installed in the target org and the running user is assigned the `rflib_Ops_Center_Access` permission set (or has equivalent read access to `rflib_Logs_Archive__b`, `rflib_Application_Event__c`, and `rflib_Logger_Settings__c`, plus update access on Logger Settings to use the `update` command).

These commands are designed to be invoked by an LLM agent (via a Claude skill or equivalent) to drive a debugging session: trigger code in the org, then read the resulting logs and adjust verbosity as needed.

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

---

### `sf rflib debug userpermissions get`

Check Salesforce user permissions (FLS, OLS, Apex access) aggregated across profile, permission sets, and permission set groups.

```bash
# Check all permissions for a user
sf rflib debug userpermissions get --target-org myOrg --user-id 0057000000XXXXXX --permission-type ALL

# Check FLS for a specific SObject
sf rflib debug userpermissions get --target-org myOrg --user-id 0057000000XXXXXX --permission-type FLS --sobject-type Account

# Check Apex class/page access
sf rflib debug userpermissions get --target-org myOrg --user-id 0057000000XXXXXX --permission-type APEX
```

#### Command Options

- `--target-org (-o)`: Username or alias of the target org *(required)*
- `--user-id (-u)`: Salesforce User ID (15 or 18 character) *(required)*
- `--permission-type (-t)`: Type of permissions: `FLS`, `OLS`, `APEX`, or `ALL` *(required)*
- `--sobject-type (-b)`: Optional SObject API name to filter FLS or OLS results (e.g. `Account`)



## RFLIB Package Commands

### `sf rflib packages upgrade`

Compares the RFLIB packages installed in the target org (RFLIB, RFLIB-FS, RFLIB-TF, RFLIB-PHAROS) with the latest versions listed in the RFLIB repository and upgrades them.

```bash
# Check the installed packages and choose which upgrades to install
sf rflib packages upgrade --target-org myOrg

# Only report the available upgrades
sf rflib packages upgrade --target-org myOrg --dryrun

# Install all available upgrades without prompting, waiting up to 60 minutes per installation
sf rflib packages upgrade --target-org myOrg --no-prompt --wait 60
```

The command first prints a table with the installed version, the latest version, and the status of each installed package. It then works through the packages in dependency order (RFLIB, RFLIB-FS, RFLIB-TF, RFLIB-PHAROS):

- **Where to find the latest versions:** read from the `packageAliases` in the RFLIB repository's [`sfdx-project.json`](https://github.com/j-fischer/rflib/blob/master/sfdx-project.json) on `master` every time the command runs, so the plugin doesn't need an update when a new RFLIB version is released. The newest alias of each package counts as its latest version, whether or not that version has been released yet (see the note below).
- **Prompts:** for each package with a newer version, the command asks whether to install it. A prompt left unanswered for five minutes counts as no.
- **Installation:** upgrades are installed one at a time by package version ID, with the same defaults as `sf package install`: all Apex in the org is compiled, name conflicts block the install, and new components are accessible to admins only.
- **Failures:** if an installation fails, or is still running when the `--wait` time elapses, the remaining upgrades are skipped because they may depend on it. An installation that timed out continues in the org; check it with `sf package install report` and the reported request ID.
- **Packages that aren't installed:** only reported, together with their latest version and package ID. The command never installs a package that isn't already present.

The running user needs permission to install packages in the target org.

> **⚠️ Read the [CHANGELOG](https://github.com/j-fischer/rflib/blob/master/CHANGELOG.md) before upgrading.** The command upgrades straight to the latest version and does not check for breaking changes between the installed and the latest version. Because every installation compiles all Apex in the org, code that doesn't match a changed RFLIB interface blocks the install. For example, upgrading RFLIB-TF to 4.0.0 requires the phased deployment described in [Upgrading to RFLIB-TF 4.0.0](Getting-Started-with-Retryable-Actions#upgrading-to-rflib-tf-400). Run the command with `--dryrun` first, and try the upgrade in a sandbox before production.

> **⚠️ The latest version may not be released yet.** A package version is added to `sfdx-project.json` when it is created, and only promoted to a released version later, when it has passed the release tests. If those changes reach `master` before the promotion, the command offers that unreleased (beta) version as the upgrade. Salesforce doesn't install beta versions in production orgs, so the installation fails there. In a sandbox or scratch org the beta version installs, but it can't be upgraded later; you would have to uninstall it first. Before you confirm an upgrade, check that the version shown under *Latest Version* has a [release tag](https://github.com/j-fischer/rflib/tags), for example `RFLIB_v11.4.0`. The tag is only created after the version has been promoted; a CHANGELOG entry can appear before that.

#### Command Options

- `--target-org (-o)`: Username or alias of the target org *(required)*
- `--dryrun (-d)`: Report the available upgrades without installing them
- `--no-prompt (-r)`: Install all available upgrades without asking for confirmation. Use it in scripts and CI jobs. Required to install upgrades when using `--json`; with `--json` alone, the command only reports
- `--wait (-w)`: Minutes to wait for each installation to complete (default 30). `0` submits the first installation request without waiting

The command requires plugin version 0.20.0 or later.

## Examples

- **Add logging to Apex classes**:
  ```bash
  sf rflib logging apex instrument --sourcepath force-app/main/default/classes
  ```
- **Preview changes for Aura components**:
  ```bash
  sf rflib logging aura instrument --sourcepath force-app/main/default/aura --dryrun
  ```
- **Instrument and format LWC components**:
  ```bash
  sf rflib logging lwc instrument --sourcepath force-app/main/default/lwc --prettier
  ```
- **Preview Flow instrumentation for the org you deploy to**:
  ```bash
  sf rflib logging flow instrument --target-org myOrg --sourcepath force-app/main/default/flows --dryrun
  ```
- **Check which RFLIB packages in an org can be upgraded**:
  ```bash
  sf rflib packages upgrade --target-org myOrg --dryrun
  ```

## Additional Resources

- [Getting Started with Logging](Getting-Started-with-Logging)
- [Ops Center Overview](Ops-Center-Overview)

## Contribute

We welcome contributions to enhance the RFLIB plugin. Visit the [GitHub repository](https://github.com/j-fischer/rflib-plugin) for more details on how to contribute.
