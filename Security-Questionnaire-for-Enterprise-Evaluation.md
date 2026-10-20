This page answers the questions an enterprise security team would normally send to a software vendor, so teams evaluating RFLIB can hand it straight to their security team and focus the review on what is left to decide. Every answer was checked against the source code of **RFLIB 11.4.0, RFLIB-FS 4.0.0, RFLIB-TF 4.0.0 and RFLIB-PHAROS 1.0.0**, and each one names the file, folder or setting it is based on.

**Last reviewed:** 4 October 2026

---

## How to Use This Page

RFLIB is a free, open-source Salesforce framework, so there is no vendor to send a questionnaire to. This page pre-answers those questions on the project's behalf.

**Scope.** The RFLIB packages as installed into a Salesforce org: logging (Apex, LWC, Aura, Flow, OmniStudio), log event storage and archiving, feature switches, the trigger framework, and application event tracking. Code you build on top of RFLIB, and Salesforce itself, are out of scope except where they share responsibility.

**Alignment.** Questions follow the domains used in common third-party risk frameworks (SIG Lite, CSA CAIQ, ISO/IEC 27001:2022 Annex A, SOC 2 Trust Services Criteria, NIST CSF 2.0). The [Compliance Framework Mapping](#compliance-framework-mapping) section maps them.

**Steps.**

1. Confirm the RFLIB version you plan to install. If it is newer than the versions above, check the [CHANGELOG](https://github.com/j-fischer/rflib/blob/master/CHANGELOG.md) for changes that affect an answer, and re-check any answer marked *Verify*.
2. Work through the [Customer Responsibilities and Required Controls](#customer-responsibilities-and-required-controls) checklist for your org's configuration.
3. Attach this page to your third-party or open-source intake ticket.

### Answer Legend

| Answer | Meaning |
| --- | --- |
| Yes | Control is provided by RFLIB as shipped |
| Partial | RFLIB provides the capability; configuration is required to meet the control |
| No | Not provided; a compensating control is noted |
| Customer | The control is the installing organization's responsibility |
| Platform | The control is inherited from Salesforce |
| Verify | Could not be confirmed from the source code; the row says what to check |

---

## Product Overview and Component Inventory

RFLIB (Reliability Force) is a BSD-3-Clause licensed library of four Salesforce unlocked packages plus optional developer tooling. All server-side code runs inside your own Salesforce org; there is no RFLIB-hosted service.

| Component | Delivery | What it does | Security relevance |
| --- | --- | --- | --- |
| RFLIB (core), 11.4.0 at last review | Unlocked package | Logging for Apex, LWC, Aura, Flow and OmniStudio; Platform Event log publishing; Big Object log archive; masking; Ops Center (Log Monitor, Permissions Explorer, Management Console, Application Event Dashboard, and from 11.5.0 the Application Event Archive with the Big Object Explorer); optional forwarding to Slack, Teams, Google Chat, Azure App Insights, OpenTelemetry and a generic HTTP endpoint | Processes and stores diagnostic data that may contain personal or confidential data; can send data outside Salesforce |
| RFLIB-FS (Feature Switches), 4.0.0 | Unlocked package | Custom Metadata feature toggles with global, profile, public group and user overrides | Can change application behaviour in production without a deployment |
| RFLIB-TF (Trigger Framework), 4.0.0 | Unlocked package | Metadata-driven trigger handlers, recursion control, Retryable Actions via Platform Events | Includes a "Bypass All Triggers" custom permission; runs on every DML on objects where you add a trigger |
| RFLIB-PHAROS, 1.0.0 | Unlocked package (optional) | Integration with the third-party Pharos AI service | Hands log data to the Pharos package, which sends it to Pharos |
| rflib npm package | npm | Server-side logger for Node.js and Lightning Web Runtime apps | Third-party dependency in your JavaScript supply chain |
| rflib-plugin | Salesforce CLI plugin | Auto-instruments Apex, LWC, Aura and Flows; debug commands that read logs and tune logger settings | Developer workstation tool with org credentials; writes code changes |

Install only the packages you need. Most enterprise reviews cover RFLIB core, then add RFLIB-FS and RFLIB-TF if used. RFLIB-PHAROS and each outbound notification or telemetry feature create a data flow to a third party, which usually needs its own third-party review.

---

## Governance, Licensing and Support (GOV)

RFLIB is maintainer-led open source with no commercial support contract, SLA or indemnity. That is the main governance gap; [Customer Responsibilities and Required Controls](#customer-responsibilities-and-required-controls) covers how to offset it.

| ID | Question | Answer | Response and evidence |
| --- | --- | --- | --- |
| GOV-01 | Who owns and maintains the software? | Yes | Copyright held by Johannes Fischer. Maintained on GitHub at [j-fischer/rflib](https://github.com/j-fischer/rflib), with outside contributions arriving as pull requests. Evidence: `LICENSE`, GitHub contributors list. |
| GOV-02 | Under what license is it distributed? | Yes | BSD 3-Clause. Permissive; allows commercial use, modification and redistribution with attribution. No copyleft obligations. Evidence: `LICENSE`, `license` in `package.json`. |
| GOV-03 | Are bundled third-party components and their licenses disclosed? | Yes | The README lists the Beyond The Cloud SOQL library (MIT), the ConfirmationDialog component (BSD-3-Clause, shared with the author's permission), and one icon under a CC Attribution license. Evidence: `README.md`, sections "Third Party Sources" and "Attribution". |
| GOV-04 | Is there a commercial support agreement or SLA? | No | Support is best-effort through [GitHub Issues](https://github.com/j-fischer/rflib/issues) and this wiki. Compensating control: internal ownership (CUS-01). |
| GOV-05 | Is there a warranty or indemnity? | No | Provided "as is" under the BSD license disclaimer. Standard for open source. |
| GOV-06 | Is there a published change history? | Yes | `CHANGELOG.md` lists every package version with its package ID and install link. Each release is tagged in Git (for example `RFLIB_v11.4.0`), and GitHub Releases carry release notes. There is no published forward-looking roadmap. |
| GOV-07 | Is the project actively maintained? | Yes | Over 1,500 commits on `master`, more than 200 of them in 2026, and over 200 GitHub stars at last review. RFLIB 11.4.0 was tagged in September 2026. Check commit recency on GitHub before approval. |
| GOV-08 | Does the project hold a SOC 2 report or ISO 27001 certificate? | No | Not applicable to a self-hosted library with no hosted service. Controls are inherited from your Salesforce org and your own SDLC. |
| GOV-09 | Has the package passed Salesforce AppExchange Security Review? | No | None of the packages has been through AppExchange Security Review. They are distributed as unlocked packages without a namespace and installed by package version ID, not listed on AppExchange as managed packages. Evidence: `sfdx-project.json` (`"namespace": ""`), install links in `CHANGELOG.md`. Compensating control: your own code review and static scan (SDL-06, CUS-03). |
| GOV-10 | What is the key-person risk? | Partial | Primarily one maintainer, who authors most changes. Mitigated because the full source is public and the license allows you to fork and maintain it yourself. |

---

## Architecture and Data Flow (ARC)

Everything RFLIB does happens inside your Salesforce org; data only leaves when an admin turns on a forwarder or the Pharos integration. That makes the forwarders, the archive and Ops Center access the three places to focus the review.

```mermaid
flowchart LR
    subgraph org["Your Salesforce org"]
        code["Your code<br/>Apex, LWC, Aura, Flow, OmniStudio"]
        logger["RFLIB logger<br/>level filters, opt-in masking"]
        event["Log Event<br/>Platform Event, about 72 hours"]
        archive["Log archive<br/>Big Object, kept until deleted"]
        ops["Ops Center<br/>Ops Center Access only"]
        fwd["Forwarders<br/>off by default"]
        rfpharos["RFLIB-PHAROS<br/>off by default"]
        pharospkg["Pharos package<br/>installed separately"]
        code --> logger --> event
        event --> archive
        event --> ops
        event --> fwd
        event --> rfpharos --> pharospkg
    end
    subgraph ext["Outside your org, only when enabled"]
        chat["Chat alerts<br/>Slack, Teams, Google Chat"]
        siem["Telemetry / SIEM<br/>OpenTelemetry, App Insights, HTTP callout"]
        pharos["Pharos AI"]
    end
    fwd -- "HTTPS via Named Credentials" --> chat
    fwd -- "HTTPS via Named Credentials" --> siem
    pharospkg -- "Pharos's own connection" --> pharos
```

Masking runs in the logger, before the Log Event is published, so the archive, Ops Center and every forwarder receive the masked text. Email alerts to the Apex Exception Email list are a further channel, sent by Salesforce itself. RFLIB-PHAROS uses no Named Credential: it publishes Pharos's own log event inside your org, and the Pharos package sends the data to Pharos (see [Getting Started with Pharos Integration](Getting-Started-with-Pharos-Integration)).

| ID | Question | Answer | Response and evidence |
| --- | --- | --- | --- |
| ARC-01 | Where does the software run? | Platform | Entirely in your Salesforce org: Apex, Lightning components, Flows, Platform Events, Big Objects, custom settings and Custom Metadata. There is no RFLIB-hosted service. |
| ARC-02 | Is each installation isolated from other customers? | Yes | Each install lives only in the org that installed it. Nothing is shared between customers. |
| ARC-03 | Can installed code be changed in production? | Partial | Unlocked package metadata is not locked, so users with deploy or Author Apex rights can modify it. Keep those rights limited and deploy only through your pipeline. |
| ARC-04 | What does it add to the data model? | Yes | Its own Platform Events (`rflib_Log_Event__e`, `rflib_Application_Event_Occurred_Event__e`, `rflib_Big_Object_Stat_Event__e`; RFLIB-TF adds `rflib_Retryable_Action__e` and `rflib_Retryable_Action_After_Commit__e`), Big Objects (`rflib_Logs_Archive__b`, `rflib_Application_Event_Archive__b`), custom objects (`rflib_Application_Event__c`, `rflib_Big_Object_Stat__c`, and `rflib_Log__c`, which the package does not write to), the `rflib_Logger_Settings__c` custom setting, Custom Metadata types, Apex, Lightning components and Flows. It adds no fields to standard objects. Flows subscribe to Salesforce's `BatchApexErrorEvent`, `FlowExecutionErrorEvent` and `PlatformStatusAlertEvent` (see [Getting Started with Platform Diagnostics](Getting-Started-with-Platform-Diagnostics)). RFLIB-TF runs only on objects where you add a trigger. Evidence: `objects/` and `flows/` folders of each package. |
| ARC-05 | What runs in the user's browser? | Partial | The LWC and Aura logger keeps the most recent messages (default 100, `Client_Log_Size__c`) in the browser and sends them to the server when a message at `WARN` or above is logged (`Client_Server_Log_Level__c`). Browser console output is controlled by the Client Console Log Level, which defaults to `DEBUG` (see DAT-06). Evidence: field defaults in `rflib/main/default/objects/rflib_Logger_Settings__c/fields/`. |

---

## Data Classification, Privacy and Masking (DAT)

RFLIB stores whatever developers write into log statements, so data exposure depends on your coding standards and masking rules, not the library alone. Masking exists but is off by default and does not cover the browser console or Apex debug logs.

| ID | Question | Answer | Response and evidence |
| --- | --- | --- | --- |
| DAT-01 | What data does RFLIB collect? | Yes | Log messages written by your code, a stack trace, the context name, log level and log source, the user ID, the org ID, the request or trace ID, and platform details (governor limit snapshots, browser or Node.js process details). Application Events add an event name, a related record ID and free-text "Additional Details". Evidence: event fields set in `rflib_DefaultLogger.cls`. |
| DAT-02 | Can logs contain personal data (PII) or regulated data? | Customer | Yes, if developers log record contents, payloads or HTTP bodies. RFLIB does not classify data. Treat log stores at the highest classification of the data your org holds unless masking and coding standards are enforced. |
| DAT-03 | Is the product free of telemetry sent to the maintainer? | Yes | The packages send nothing to the maintainer and contain no hard-coded external endpoints. Every callout goes to a Named Credential you create (INT-03). |
| DAT-04 | Is data masking or redaction supported? | Partial | Regex-based Masking Rules (`rflib_Masking_Rule__mdt`) applied to the log messages before the Log Event is published, including Platform Diagnostics events. Off by default; enable it with `Enable_Log_Masking__c` in [Logger Settings](Logger-Settings). Masking covers the log message text only; the stack trace and platform info fields are not masked. Rule order matters because later rules can override earlier replacements. See [Masking Log Messages](Masking-Log-Messages). Evidence: `rflib_DefaultLogger.cls`, `rflib_DiagnosticEventPublisher.cls`. |
| DAT-05 | Is masking applied to Application Events? | Partial | Supported for the Additional Details field when the Global Setting `App_Event_Masking_Enabled` is `TRUE`. Default is `FALSE`. The payload is truncated to 32,768 characters. See [Global Config Settings](Global-Config-Settings). Evidence: `rflib_GlobalSettings.cls`, `MAX_ADDITIONAL_DETAIL_SIZE` in `rflib_DefaultApplicationEventService.cls`. |
| DAT-06 | Are there channels masking does not cover? | No | The browser developer console and Apex debug logs still show unmasked text. Set Client Console Log Level and System Debug Log Level to `NONE` in production when masking is on; the general production recommendation for System Debug is `INFO` (LOG-09). Both default to `DEBUG`, so this must be changed. |
| DAT-07 | Where is data stored and in which region? | Platform | Inside your Salesforce org: Log Events (Platform Events, transient, about 72 hours), the log archive Big Object, Application Event records (custom object, moved to their own Big Object archive after 45 days by default) and Logger Settings. Data residency follows your Salesforce instance. |
| DAT-08 | Is data encrypted at rest and in transit? | Verify | Inherited from Salesforce: TLS in transit and Salesforce's standard encryption at rest. Whether Shield Platform Encryption can cover the Big Object archive fields depends on your Shield licensing and edition; check the Shield Platform Encryption documentation or your Salesforce account team before relying on it for the archive. |
| DAT-09 | Can data be located and deleted for a data subject request (GDPR, PIPEDA, CCPA)? | Partial | The Log Monitor's archive mode loads up to 50,000 records for a time range and can filter them by user. From RFLIB 11.5.0 the Ops Center's Application Event Archive tab does the same for archived Application Events, searching any field, including `Created_By_ID__c` and the text of `Additional_Details__c`. Deletion is by age only: the archive cleanup jobs and the Ops Center "Clear Archive" action delete the oldest records. There is no built-in per-user delete, because the archive index is creation date, context, log level and request ID. Masking at write time is the stronger control. See [Log Archive](Log-Archive). Evidence: `rflib_Logs_Archive__b` index, `rflib_LogArchiveCleanup.cls`. |
| DAT-10 | Can log data be exported? | Yes | Users with Ops Center access can download log files and CSV exports from the Log Monitor. In addition, `RFLIB - Ops Center Access`, `RFLIB - Enable Client Logging` and `RFLIB - Big Object Explorer Access` grant Read on the log archive Big Object (`rflib_Logs_Archive__b`). `RFLIB - Ops Center Access`, `RFLIB Archive Application Events` and `RFLIB - Big Object Explorer Access` grant Read on the Application Event archive (`rflib_Application_Event_Archive__b`), which these users can actually read from RFLIB 11.5.0, when the object changed from In Development to Deployed. Big Objects have no record-level sharing, so any holder whose profile allows API access can query the whole archive through the API. Factor this into DAT-02 and CUS-05. Evidence: `rflib/main/default/permissionsets/`. |

---

## Identity and Access Management (IAM)

RFLIB has no identities of its own; access runs entirely through Salesforce users, permission sets and custom permissions. Two assignments need tight control: Ops Center access, which exposes all log data and, in RFLIB 11.4.0 and earlier, carries administrator-level capabilities, and the trigger bypass permission.

| ID | Question | Answer | Response and evidence |
| --- | --- | --- | --- |
| IAM-01 | Does the product have its own user store, credentials or SSO? | Platform | No. Users authenticate to Salesforce; MFA and SSO policies apply unchanged. |
| IAM-02 | How is access to log data and admin functions controlled? | Yes (from 11.5.0) | Through the permission set **RFLIB - Ops Center Access** (`rflib_Ops_Center_Access`). It grants the Ops Center app and its tabs (Log Monitor, Application Events Dashboard, Logger Settings, Management Dashboard, Permissions Explorer, and from 11.5.0 Application Event Archive), Read on Log Events and both archives, Delete on the log archive, and the API Enabled user permission. It also grants the Management Console's Apex controllers, which from **RFLIB 11.5.0** check the caller's own permissions on the server: assigning or removing permission sets requires `Assign Permission Sets`, changing public group membership requires the caller's own right to change that group in Setup, and editing custom settings requires create, edit or delete access to the setting (`Customize Application` or `Configure Custom Settings`); all three write in user mode, and the custom settings editor only writes custom setting records. The Apex Job Scheduler, which the platform does not restrict, only schedules and aborts the three RFLIB jobs and the classes an administrator lists in the `Ops_Center_Schedulable_Classes` Global Setting (custom metadata, so changing it takes metadata deploy rights or `Customize Application`). Any holder of the permission set can still schedule and abort those jobs. **In RFLIB 11.4.0 and earlier** these controllers ran in system mode without these checks, so a holder could, by calling them directly, assign any permission set to anyone including themselves, change any group's membership, schedule any Schedulable class, abort any scheduled job and write custom settings. On those versions treat the permission set as administrator-level and upgrade. See [Ops Center Management Console](Ops-Center-Management-Console). Evidence: `rflib_Ops_Center_Access.permissionset-meta.xml`, `rflib_UserPermSetManagerController.cls`, `rflib_PublicGroupMemberManagerController.cls`, `rflib_ApexJobSchedulerController.cls`, `rflib_CustomSettingsEditorController.cls`. |
| IAM-03 | Is access role-based and least-privilege? | Partial | Six permission sets separate the main roles: **RFLIB - Ops Center Access** (`rflib_Ops_Center_Access`); **RFLIB - Enable Client Logging** (`rflib_Enable_Client_Logging`, intended for all users; Create and Read on Log Events and the log archive); **RFLIB Create Application Event** (`rflib_Create_Application_Event`); **RFLIB Archive Application Events** (`rflib_Archive_Application_Events`); **RFLIB - Big Object Explorer Access** (`rflib_Big_Object_Explorer_Access`, since 11.5.0; the Big Object Explorer and Read on both archive Big Objects, without the rest of the Ops Center); and, in RFLIB-FS, **RFLIB - Enable Client Feature Switches** (`rflib_Enable_Client_Feature_Switches`). There is no finer split inside the Ops Center, for example read-only logs versus settings changes. Build custom permission sets if you need that separation. |
| IAM-04 | Are there privileged bypass mechanisms? | Yes | RFLIB-TF ships the custom permission **RFLIB Bypass All Triggers** (`rflib_Bypass_All_Triggers`). Anyone holding it skips all RFLIB trigger handlers, including validation or audit logic in them. No shipped permission set includes it, so it only takes effect once you add it to one. The feature switches `rflib_Disable_All_Triggers` and `rflib_Disable_All_Retryable_Actions` have the same effect for the users, profiles or groups they are scoped to. Treat all three as privileged; grant them only to integration or data-migration users with approval. See [Getting Started with the Trigger Framework](Getting-Started-with-the-Trigger-Framework). Evidence: `rflib_TriggerManager.cls`, `rflib_RetryableActionManager.cls`. |
| IAM-05 | Who can change logging behaviour in production? | Partial | Anyone who can edit the `rflib_Logger_Settings__c` custom setting ("Customize Application" or "Configure Custom Settings"), either in Setup or through the Ops Center's Logger Settings tab. From RFLIB 11.5.0 the tab enforces that access on the server; in RFLIB 11.4.0 and earlier any holder of Ops Center Access could edit the settings through it (see IAM-02). Changes apply immediately without deployment. Besides log levels, the settings name the Apex classes that run on every log statement (`Logger_Factory_Class__c`, `Log_Finalizer_Class__c`, `Log_Timer_Class__c`, `Application_Event_Logger_Class__c`). Restrict both access paths; monitor via Setup Audit Trail. See [Logger Settings](Logger-Settings). |
| IAM-06 | Who can change feature switches in production? | Partial | Feature switches are Custom Metadata (`rflib_Feature_Switch__mdt`), so changes need metadata deploy rights or "Customize Application". This is a production change channel outside your normal release pipeline. |
| IAM-07 | Does Apex enforce sharing, CRUD and FLS? | Partial | **Sharing:** most classes declare `with sharing` (48 across the four packages) or `inherited sharing` (9). Four core classes and one RFLIB-FS class declare `without sharing`: `rflib_DefaultLogger`, `rflib_DefaultLogTimer` and `rflib_LogLevel` (logging internals, no record queries); `rflib_FeatureSwitch` (reads the running user's profile and public group membership to resolve switch values); and `rflib_PublicGroupMemberManagerController` (manages public group membership from the Management Console; see IAM-02). The bundled SOQL library has a `without sharing` inner class used only when a query opts in. The remaining classes, mostly utilities, interfaces and handlers, omit a declaration and run in the caller's mode; this includes `rflib_PharosLogAction` in RFLIB-PHAROS. **CRUD/FLS:** from RFLIB 11.5.0 the Management Console controllers that change permission set assignments, public group membership and custom settings check object access with describe calls and write with user-mode DML (`AccessLevel.USER_MODE`), so CRUD, FLS and the platform's own Setup checks apply to the caller (IAM-02). From RFLIB 11.5.0 the Big Object Explorer (`rflib_BigObjectQueryController`), which backs the Application Event Archive tab, always queries in user mode (`AccessLevel.USER_MODE`): it leaves out fields the caller cannot read, and its App Builder configuration cannot widen access. Otherwise no class uses `WITH SECURITY_ENFORCED`, `WITH USER_MODE` or `stripInaccessible`. Queries built with the bundled `rflib_SOQL` library run in user mode by default, but the archive classes opt into system mode, and other inline SOQL and DML run in system mode. Access is controlled by which permission sets grant the Apex classes (IAM-02, IAM-03). The Permissions Explorer reads profile and permission metadata org-wide by design. Evidence: class declarations in `*/main/default/classes/`. |
| IAM-08 | Can Experience Cloud (community) users generate logs? | Partial | Yes, if they are assigned the client logging permission set. No RFLIB component targets Experience Cloud pages, but your own components there can use the logger. Log settings can be targeted at community profiles. Assess whether guest or external users should be able to publish events. |
| IAM-09 | Is access periodically reviewed? | Customer | The Management Console lists users with Ops Center access and users missing client logging access. Include both, and any assignment of the bypass permission, in your quarterly access review. |

---

## Secure Development Lifecycle and Supply Chain (SDL)

RFLIB has a solid engineering baseline (CI on every push, Apex, Jest and end-to-end tests, a Flow scan, coverage reporting, zero runtime npm dependencies) but no security-focused static scan of Apex or Lightning code. Your own static scan before first install and each upgrade closes that gap.

| ID | Question | Answer | Response and evidence |
| --- | --- | --- | --- |
| SDL-01 | Is source code publicly available for review? | Yes | Full source for all packages, the npm logger and the [CLI plugin](RFLIB-Plugin-for-Salesforce-CLI) is on GitHub. |
| SDL-02 | Is there automated CI on every change? | Yes | A CircleCI workflow runs on every pushed branch: deploy to a scratch org, Apex tests, LWC Jest tests, Playwright end-to-end tests and a Flow scan. Coverage is reported to Codecov from `master`. Evidence: `.circleci/config.yml`. |
| SDL-03 | Is there automated testing? | Yes | Apex tests (also required by Salesforce for package creation), LWC Jest unit tests, and Playwright end-to-end tests, all run in CI. Evidence: `.circleci/config.yml`, `e2e/`, `playwright.config.ts`. |
| SDL-04 | Are linting and code-quality gates enforced? | Partial | A Husky pre-commit hook runs Prettier, ESLint (Salesforce LWC, Aura and Lightning rules) and cspell through lint-staged. The hook runs on the committer's machine; CI does not run ESLint, so linting is not enforced on every change. Evidence: `.husky/pre-commit`, `lint-staged` in `package.json`. |
| SDL-05 | Is peer review required before merge? | Partial | External contributions arrive as pull requests reviewed by the maintainer. The `master` branch ruleset blocks deletion and force pushes but does not require pull requests, reviews or passing checks, so the maintainer's own changes may not have a second reviewer. |
| SDL-06 | Is static application security testing (SAST) performed? | Partial | CI runs Lightning Flow Scanner on the core package's Flows and fails on errors (`scan_flows` job, `gulp scan-flow`). No security-focused static scan runs on Apex or Lightning components: there is no Salesforce Code Analyzer, PMD ruleset or CodeQL job, and GitHub code scanning has no analyses. Compensating control: run Salesforce Code Analyzer (PMD, ESLint, Graph Engine) on the version you install (CUS-03). Evidence: `.circleci/config.yml`, `gulpfile.js`, `package.json`. |
| SDL-07 | Is dynamic testing or penetration testing performed? | No | None published. Compensating control: include RFLIB's Lightning components and Apex controllers in your org's periodic pen test scope. |
| SDL-08 | What third-party code is bundled? | Yes | Beyond The Cloud SOQL library (MIT, redistributed as `rflib_SOQL`) and a ConfirmationDialog component (BSD-3-Clause, `rflibConfirmationDialog`). The rflib npm package declares no runtime dependencies. Evidence: `README.md`, `"dependencies": {}` in `package.json`. |
| SDL-09 | Is a Software Bill of Materials (SBOM) available? | No | Not published. The dependency surface is small enough to generate one yourself from the repository with a CycloneDX or SPDX tool. |
| SDL-10 | How is release integrity assured? | Partial | Unlocked package versions are built and hosted by Salesforce and installed by the immutable `04t` package version ID listed in `CHANGELOG.md`. There is no separate code signing. Install only by the documented package ID. The README also offers a "Deploy to Salesforce" button that deploys the current `master` branch through a third-party service (githubsfdeploy); avoid it for production. |
| SDL-11 | Can the customer pin versions and control upgrades? | Yes | Unlocked packages never auto-upgrade. You choose when to install a new version and can test it in a sandbox first. |

---

## Logging, Monitoring, Retention and Disposal (LOG)

RFLIB improves operational monitoring, but its archive keeps records until something deletes them. Set a retention period and schedule the cleanup jobs before go-live.

| ID | Question | Answer | Response and evidence |
| --- | --- | --- | --- |
| LOG-01 | How long is log data retained? | Partial | Log Events (Platform Events) are visible for about 72 hours. Archived logs in the Big Object stay until deleted. Archiving is off by default (`Archive_Log_Level__c` = `NONE`); the recommended production level is `ERROR`. Application Event records move to their archive after 45 days by default. See [Log Archive](Log-Archive). |
| LOG-02 | Is automated retention and disposal supported? | Partial | The schedulable cleanup jobs `rflib_LogArchiveCleanup` and `rflib_ApplicationEventArchiveCleanup` (since 9.2.0) delete archive records older than the Global Settings `Log_Archive_Retain_X_Days` and `Application_Event_Archive_Retain_X_Days` (default 180 days each). They are not scheduled at install; schedule them from the [Management Console](Ops-Center-Management-Console) to match your retention policy. See [Global Config Settings](Global-Config-Settings). |
| LOG-03 | Are configuration changes audited? | Platform | Changes to custom settings, Custom Metadata, permission sets and package installs appear in Salesforce Setup Audit Trail. RFLIB does not keep its own audit log of settings changes. |
| LOG-04 | Are access to and export of log data audited? | Platform | Not by RFLIB. Use Salesforce Event Monitoring (Shield) if you need to track who viewed or downloaded logs. |
| LOG-05 | Can security-relevant errors raise alerts? | Yes | Email alerts to the Apex Exception Email list at a chosen level (`FATAL` recommended), and optional [Slack](Logging-to-Slack), [Microsoft Teams](Logging-to-Microsoft-Teams) or [Google Chat](Logging-to-Google-Chat) notifications. |
| LOG-06 | Can logs be forwarded to a SIEM or central log platform? | Yes | Generic HTTP callout forwarding plus built-in options for [Azure Application Insights](Logging-to-Azure-App-Insights) and [OpenTelemetry](Logging-to-OpenTelemetry) (OTLP/HTTP), for example [AWS CloudWatch](Logging-to-AWS-CloudWatch) or an OpenTelemetry collector feeding your SIEM. Off by default. |
| LOG-07 | Can log integrity be guaranteed (tamper-evidence)? | No | Holders of Ops Center Access have Delete on the log archive and can clear records. For evidentiary logs, forward to an immutable external store (LOG-06). |
| LOG-08 | Are Salesforce platform failures captured? | Yes | Since RFLIB 11.3, [Platform Diagnostics](Getting-Started-with-Platform-Diagnostics) turns Salesforce's own events (batch Apex failures, screen flow errors, platform status alerts) into RFLIB log events. It is on by default and reports at `FATAL`, so these events reach any forwarder you enable. |
| LOG-09 | What are the recommended production log levels? | Yes | Per [Logger Settings](Logger-Settings): Client Console `NONE`, System Debug `INFO`, Log Event Reporting `WARN`, Email `FATAL`, Archive `ERROR`. Shipped defaults are more verbose (Client Console and System Debug `DEBUG`), so change them after install. |

---

## Integrations, Network and External Connectivity (INT)

All outbound integrations are off by default and route through Salesforce Named Credentials, so secrets stay out of code and every destination is an explicit admin decision. Each one you enable is a new data flow to a third-party processor and usually needs its own approval.

| ID | Question | Answer | Response and evidence |
| --- | --- | --- | --- |
| INT-01 | Are outbound network calls disabled by default? | Yes | Every forwarder level in Logger Settings defaults to `NONE` (`Slack_Log_Level__c`, `Teams_Log_Level__c`, `Google_Chat_Log_Level__c`, `App_Insights_Log_Level__c`, `OTel_Log_Level__c`, `HTTP_Callout_Log_Level__c`, and `Pharos_Log_Level__c` in RFLIB-PHAROS). With defaults, data stays inside Salesforce. Evidence: field defaults in `rflib_Logger_Settings__c`. |
| INT-02 | Which external destinations are supported? | Yes | Slack, Microsoft Teams and Google Chat webhooks; Azure Application Insights; any OTLP/HTTP JSON endpoint (AWS CloudWatch Logs, OpenTelemetry collectors, Grafana, Datadog, Splunk and others); a generic HTTP callout; Pharos AI via RFLIB-PHAROS. Separately, the Permissions Explorer's optional REST API mode calls back into your own org's REST API. |
| INT-03 | How are credentials and secrets stored? | Yes | In Named Credentials and External Credentials that you create; the packages ship none. Each callout uses a fixed name: Slack `RFLIB_SLACK_WEBHOOK`, Microsoft Teams `RFLIB_TEAMS_WEBHOOK`, Google Chat `RFLIB_GOOGLE_CHAT_WEBHOOK`, Azure App Insights `RFLIB_APP_INSIGHTS`, OpenTelemetry `RFLIB_OTEL_LOGS`, generic HTTP callout (also used for AWS CloudWatch) `RFLIB_HTTP_CALLOUT_LOG`, and Permissions Explorer REST mode `rflib_SF_REST_API`. RFLIB-PHAROS uses no Named Credential. AWS destinations support Signature Version 4. No secrets in code or custom settings. Evidence: `callout:` endpoints in `rflib/main/default/classes/`. |
| INT-04 | What data leaves the org when forwarding is enabled? | Partial | Log messages (masked if masking is on), stack traces, context, request ID, org ID, end-user ID, and platform details such as governor limits and browser user agent. Chat notifications carry a summary of the log event. |
| INT-05 | Is data encrypted in transit to external endpoints? | Platform | Salesforce callouts use HTTPS/TLS. Confirm every Named Credential URL uses `https`. |
| INT-06 | Which identity performs the callouts? | Partial | The `RFLIB Log Event Handler` flow is triggered by the Log Event Platform Event, so it runs as the Automated Process user unless you configure a different running user. That identity needs principal access to each External Credential; grant it to that user only. The Management Console's autoproc Permission Set Manager can assign the permission set. Evidence: `rflib_Log_Event_Handler.flow-meta.xml`. |
| INT-07 | Are failures and retries handled safely? | Partial | OpenTelemetry forwarding is fire-and-forget: no retries, failures recorded as application events. Retryable Actions in RFLIB-TF retry up to 8 times via Platform Events. Neither blocks the business transaction. |
| INT-08 | Is the product free of public inbound endpoints (REST, web services, public sites)? | Yes | There are no `@RestResource` classes, `webservice` methods, `@RemoteAction` methods, Visualforce pages, Sites or email services, and no component targets Experience Cloud. Server-side entry points are `@AuraEnabled` methods for the Lightning components, invocable actions for Flow, and one `global` `Callable` class for OmniStudio (`rflib_OmniStudioRemoteActions`). All are reachable only by authenticated users who are granted the class. Evidence: search of `*/main/default/classes/`. |
| INT-09 | Does the Node.js or LWR logger send data to Salesforce? | Partial | Yes. The logger never authenticates on its own; your Node process supplies the Salesforce connection (for example a jsforce connection) and the logger publishes Log Events through it. Store those credentials in your secrets manager and use a dedicated integration user. Evidence: `dist/rflibLogger.js`, `node/README.md`. |
| INT-10 | Does the CLI plugin access production? | Customer | It uses the developer's authenticated Salesforce CLI session and can read logs and change logger settings. Restrict production use to approved admins. See [RFLIB Plugin for Salesforce CLI](RFLIB-Plugin-for-Salesforce-CLI). |

---

## Vulnerability Management and Incident Response (VUL)

The repository has no `SECURITY.md` and no private reporting channel, so there is currently no defined way to report a vulnerability privately or be told about one. This is the most significant governance gap.

| ID | Question | Answer | Response and evidence |
| --- | --- | --- | --- |
| VUL-01 | Is there a published vulnerability disclosure policy? | No | The repository has no `SECURITY.md`, and GitHub private vulnerability reporting is not enabled. The only reporting channel is public GitHub Issues, which is not suitable for undisclosed vulnerabilities. |
| VUL-02 | Is the product free of published security advisories or CVEs? | Yes | None published on GitHub at last review. Absence of advisories is not evidence of absence of vulnerabilities. |
| VUL-03 | What are remediation timelines by severity? | No | No committed timelines. Compensating control: because you hold the source, you can patch and deploy a fix yourself (fork or source deploy) if the maintainer is unavailable. |
| VUL-04 | How are customers notified of security fixes? | Partial | Through GitHub Releases and `CHANGELOG.md` only. Watch the repository for releases and route notifications to the owning team. |
| VUL-05 | Is dependency vulnerability scanning in place? | Partial | Dependabot alerts and Dependabot security updates are enabled on the repository, covering the npm development dependencies in `package-lock.json`. The npm package has no runtime dependencies, and development dependencies do not ship to your org. The vendored Apex SOQL library (`rflib_SOQL`) is not tracked by Dependabot; include it in your own scan (SDL-06). There is no CodeQL or other code scanning. |
| VUL-06 | How would an incident involving RFLIB be contained? | Customer | Set log levels to `NONE` and disable forwarders via Logger Settings (no deployment needed). Disable trigger handlers through Custom Metadata or the `rflib_Disable_All_Triggers` feature switch. Remove Ops Center access. Uninstall the package as a last resort. |
| VUL-07 | Are customer orgs and data isolated from the maintainer? | Yes | The maintainer has no access to any installing org. Incident response sits entirely with your team and Salesforce. |

---

## Availability, Resilience and Platform Limits (AVL)

RFLIB's availability is Salesforce's availability; the realistic risk is RFLIB consuming shared org limits, not an outage. Verbose log levels in production are the usual cause.

| ID | Question | Answer | Response and evidence |
| --- | --- | --- | --- |
| AVL-01 | Does RFLIB depend on any externally hosted service to run? | Platform | No. Core logging, feature switches and the trigger framework run entirely on Salesforce. Optional forwarders degrade silently if their endpoint is down. |
| AVL-02 | Which org limits does RFLIB consume? | Partial | Platform Event publishing and delivery allocations, Big Object storage, DML statements per transaction when publishing log events, callouts when forwarding, and email invocations for alerts. |
| AVL-03 | Can limit consumption be monitored? | Yes | The [Management Console](Ops-Center-Management-Console) shows current use of the org-wide limits relevant to RFLIB. |
| AVL-04 | Can logging break a business transaction? | Partial | Publishing a log event uses DML, which can fail in contexts that disallow DML. Batched log reporting avoids this but requires code to call `publishBatchedLogEvents()`. Include this in code review standards. |
| AVL-05 | Can the trigger framework be disabled quickly in an emergency? | Yes | Handlers are activated, ordered and disabled through Custom Metadata, the `rflib_Disable_All_Triggers` feature switch turns them all off, and a bypass custom permission exists (IAM-04). |
| AVL-06 | Is there a tested rollback or uninstall path? | Partial | Unlocked packages can be uninstalled, but only after removing all references from your code, Flows and metadata. Keep a sandbox-tested rollback plan per upgrade. |
| AVL-07 | Is backup and recovery provided? | Platform | Configuration lives in custom settings and Custom Metadata and should be in your source control. Log archive backup follows your Salesforce backup tool; many tools do not cover Big Objects. |

---

## Compliance Framework Mapping

Each question set maps to the controls your auditors will test. Use this table to file evidence against your control library.

| Section | ISO/IEC 27001:2022 Annex A | SOC 2 (TSC 2017) | NIST CSF 2.0 |
| --- | --- | --- | --- |
| Governance (GOV) | A.5.19, A.5.20, A.5.21, A.5.22 | CC9.2 | GV.SC |
| Data and privacy (DAT) | A.5.12, A.5.34, A.8.11 | C1.1, C1.2, P4.1 | PR.DS-01, PR.DS-10 |
| Identity and access (IAM) | A.5.15, A.5.18, A.8.2 | CC6.1, CC6.2, CC6.3 | PR.AA-01, PR.AA-05 |
| Secure development (SDL) | A.8.25, A.8.28, A.8.29, A.8.32 | CC8.1 | PR.PS-06, ID.RA-01 |
| Logging and retention (LOG) | A.5.33, A.8.10, A.8.15, A.8.16 | CC7.2 | DE.CM-01, DE.CM-09, PR.PS-04 |
| Integrations (INT) | A.5.14, A.8.20, A.8.24 | CC6.6, CC6.7 | PR.DS-02 |
| Vulnerability and incident (VUL) | A.5.24, A.5.25, A.5.26, A.8.8 | CC7.1, CC7.3, CC7.4 | ID.RA-01, RS.MA-01 |
| Availability (AVL) | A.5.30, A.8.6, A.8.13 | A1.1, A1.2 | PR.IR-04, RC.RP-01 |

For privacy law, the data questions (DAT-02, DAT-04 to DAT-06, DAT-09, DAT-10) and outbound flows (INT-02, INT-04) are the inputs to a privacy impact assessment under GDPR, PIPEDA or CCPA.

---

## Customer Responsibilities and Required Controls

These twelve controls turn RFLIB's gaps into managed risk. Tick them off before production go-live.

- [ ] **CUS-01 Ownership.** Name an internal owner accountable for RFLIB upgrades, release monitoring and security fixes.
- [ ] **CUS-02 Installation.** Install only by the documented `04t` package ID, into a sandbox first, then promote through your normal release pipeline.
- [ ] **CUS-03 Code scan.** Run Salesforce Code Analyzer on the exact version installed and record the result; repeat on each upgrade.
- [ ] **CUS-04 Production log levels.** Set Client Console to `NONE`, System Debug to `INFO`, Log Event Reporting to `WARN`, Email to `FATAL` and Archive to `ERROR`. See [Logger Settings](Logger-Settings).
- [ ] **CUS-05 Masking.** Enable masking, add rules for your sensitive patterns (email, card numbers, government IDs, tokens), and set `App_Event_Masking_Enabled` to `TRUE`. Test in a sandbox. See [Masking Log Messages](Masking-Log-Messages).
- [ ] **CUS-06 Coding standard.** Prohibit logging credentials, session IDs, tokens and full request or response bodies. Enforce in code review.
- [ ] **CUS-07 Privileged access.** Limit `RFLIB - Ops Center Access` to administrators or a named platform team, grant `RFLIB Bypass All Triggers` and the trigger-disabling feature switches only with approval, and add all of them to your quarterly access review.
- [ ] **CUS-08 Retention.** Set `Log_Archive_Retain_X_Days` and `Application_Event_Archive_Retain_X_Days` to your retention period and schedule both archive cleanup jobs to enforce it.
- [ ] **CUS-09 Outbound flows.** Approve each enabled forwarder as a third-party data flow: HTTPS Named Credential, least-privilege principal, and a vendor review of the destination.
- [ ] **CUS-10 Release watch.** Subscribe the owning team to GitHub releases for [j-fischer/rflib](https://github.com/j-fischer/rflib) and review `CHANGELOG.md` for security-relevant changes.
- [ ] **CUS-11 External users.** Decide whether Experience Cloud and guest users may publish log events, and configure permissions to match.
- [ ] **CUS-12 Configuration as code.** Keep Logger Settings, masking rules, feature switches and trigger metadata in source control so changes are reviewable and recoverable.

---

## Considerations for Your Security Team

RFLIB runs entirely inside your Salesforce org, sends nothing externally by default, and its full source is open to review. The residual risks come from open-source governance (no SLA, no disclosure process, no published security testing), from the broad reach of Ops Center access (all log data, and administrator-level actions in RFLIB 11.4.0 and earlier), and from what your developers choose to log. RFLIB-PHAROS and each outbound forwarder add a third-party data flow that is typically assessed on its own.

| Risk | Inherent | Residual | Controls that reduce it |
| --- | --- | --- | --- |
| Personal or confidential data written to logs, consoles or the archive | High | Low | CUS-04, CUS-05, CUS-06 |
| Log archive readable through the API by every user with client logging (DAT-10) | Medium | Medium | CUS-05, CUS-06, restricting the API Enabled permission |
| No vulnerability disclosure channel, SLA or remediation timelines | Medium | Medium | CUS-01, CUS-10, ability to fork and self-patch |
| No security-focused static scan of Apex or Lightning code, no pen test, no SBOM | Medium | Low | CUS-03, SBOM generated in-house |
| Log data sent to unapproved third parties | Medium | Low | CUS-09 |
| Misuse of Ops Center access (administrator-level in RFLIB 11.4.0 and earlier, IAM-02) or trigger bypass | High | Low | CUS-07, upgrading to RFLIB 11.5.0 or later |
| Archived logs kept indefinitely | Medium | Low | CUS-08 |
| Org limit exhaustion from verbose logging | Low | Low | CUS-04, Management Console monitoring |

### Open Items

- [ ] **VUL-01:** there is no `SECURITY.md` and GitHub private vulnerability reporting is not enabled.
- [x] **IAM-02:** resolved in RFLIB 11.5.0. The Ops Center controllers that change permission set assignments, public group membership, scheduled jobs and custom settings now check the caller's permissions on the server. RFLIB 11.4.0 and earlier do not.
- [ ] **DAT-10:** `RFLIB - Enable Client Logging`, intended for all users, includes Read on the log archive Big Object.
- [ ] **SDL-06:** no security-focused static scan of Apex or Lightning code runs in CI.
- [ ] **DAT-08:** confirm whether Shield Platform Encryption covers the Big Object archive under your Shield licensing.

### Sources

Checked 4 October 2026 against the `master` branch at the `RFLIB_v11.4.0` tag.

- [RFLIB repository and README](https://github.com/j-fischer/rflib)
- [LICENSE (BSD 3-Clause)](https://github.com/j-fischer/rflib/blob/master/LICENSE)
- [CHANGELOG.md](https://github.com/j-fischer/rflib/blob/master/CHANGELOG.md)
- [package.json (npm package dependencies)](https://github.com/j-fischer/rflib/blob/master/package.json)
- [sfdx-project.json (package definitions)](https://github.com/j-fischer/rflib/blob/master/sfdx-project.json)
- [CircleCI configuration](https://github.com/j-fischer/rflib/blob/master/.circleci/config.yml)
- [Permission sets](https://github.com/j-fischer/rflib/tree/master/rflib/main/default/permissionsets)
- [Repository security overview](https://github.com/j-fischer/rflib/security)
- [rflib-plugin for Salesforce CLI](https://github.com/j-fischer/rflib-plugin)
- Wiki: [Logger Settings](Logger-Settings), [Masking Log Messages](Masking-Log-Messages), [Log Archive](Log-Archive), [Global Config Settings](Global-Config-Settings), [Ops Center Management Console](Ops-Center-Management-Console), [Ops Center Permissions Explorer](Ops-Center-Permissions-Explorer), [Logging to OpenTelemetry](Logging-to-OpenTelemetry)
