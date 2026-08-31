## Overview

Salesforce publishes a handful of Platform Events of its own whenever something inside the platform fails: a batch Apex job that ended with an unhandled exception, a screen flow that errored out on a user, or an internal service raising an alert while processing a request. Until RFLIB 11.3 those events were ignored by the library.

Since **RFLIB 11.3**, RFLIB subscribes to them and republishes each one as a regular `rflib_Log_Event__e`. A platform failure therefore reaches everything that already hangs off the log event pipeline, with no additional configuration:

- the [Log Monitor](Ops-Center-Logging-Dashboard) and the [Log Archive](Log-Archive)
- the [Slack](Logging-to-Slack), [Microsoft Teams](Logging-to-Microsoft-Teams), [Google Chat](Logging-to-Google-Chat), and email notifications
- the [Azure Application Insights](Logging-to-Azure-App-Insights), [OpenTelemetry](Logging-to-OpenTelemetry) / [AWS CloudWatch](Logging-to-AWS-CloudWatch), and HTTP forwarders

None of this requires Salesforce Shield or the Event Monitoring add-on. All three events are available in every org at no extra cost.

> **⚠️ Upgrade impact:** Diagnostic reporting is **enabled by default** and reports at `FATAL`. As soon as you upgrade to RFLIB 11.3, Salesforce diagnostics start reaching the notification channels and forwarders already configured in your org. If that is not what you want, create the Global Settings described in [Turning a Source Off](#turning-a-source-off) before or right after the upgrade.

---

## What Is Reported

| Salesforce Event | Salesforce publishes it when | Prerequisite |
|------------------|------------------------------|--------------|
| `BatchApexErrorEvent` | A batch Apex job fails with an unhandled exception. | The batch class must declare `Database.RaisesPlatformEvents`. |
| `FlowExecutionErrorEvent` | A screen flow fails at runtime. | None. |
| `PlatformStatusAlertEvent` | An internal Salesforce service raises an alert while processing a request, for example a Next Best Action strategy. | None. |

### Opting a Batch Job In

Salesforce only publishes `BatchApexErrorEvent` for batch classes that declare the marker interface, so your existing batch jobs are not covered until they do:

```apex
public class MyBatchJob implements Database.Batchable<SObject>, Database.RaisesPlatformEvents {
    // ...
}
```

Adding the interface has no other effect on the job.

---

## What the Log Event Looks Like

Every diagnostic is converted into a log event with the following values:

| Log Event Field | Value |
|-----------------|-------|
| `Log_Level__c` | Always `FATAL`. Within RFLIB, FATAL means that an asynchronous unit of work terminated without recovering, which is exactly what these events report. The level is deliberately **not** configurable. |
| `Log_Source__c` | `Platform` — a log source introduced in 11.3 alongside `Apex`, `Flow`, `LWC`, `Aura`, and `OmniStudio`. Type `Platform` into the Log Monitor's **Source** filter to list only platform diagnostics. |
| `Context__c` | The API name of the originating event: `BatchApexErrorEvent`, `FlowExecutionErrorEvent`, or `PlatformStatusAlertEvent`. Use the **Context** filter to narrow the list to one diagnostic source. |
| `Request_ID__c` | The Request ID of the transaction that failed, so the diagnostic lines up with the Apex debug log and the RFLIB log statements of the same transaction. `FlowExecutionErrorEvent` does not carry a Request ID, so the Interview GUID is reported in its place — it identifies the failed flow interview, but it does not correlate to other log statements. Blank values are reported as `NULL`. |
| `Log_Messages__c` | A single human-readable line describing the failure (formats below). [Masking Rules](Masking-Log-Messages) are applied when `Enable Log Masking` is turned on in the [Logger Settings](Logger-Settings). |
| `Stacktrace__c` | The stacktrace of the failure, when the source event provides one. Only `BatchApexErrorEvent` does. |
| `Platform_Info__c` | The remaining fields of the source event, serialized as JSON. They are shown on the **Platform Info** tab of the Log Event Viewer, and `rflib_PlatformInfoTransformer` flattens them into individually filterable attributes for the OpenTelemetry and Application Insights forwarders. Fields the source event left empty are dropped. |
| `Source_System_ID__c` | The Org ID, the same value as for application log events. |

Because diagnostics arrive at `FATAL`, they clear every notification and forwarding threshold that is not set to `NONE`, and they are written to the Log Archive unless `Archive Log Level` is `NONE`.

### Batch Apex Errors

```
Batch Apex job <AsyncApexJobId> failed during the <Phase> phase: <ExceptionType>: <Message>
Job Scope: <JobScope>
```

The `Job Scope` line is omitted when the event carries none, and it is labelled `Job Scope (truncated)` when Salesforce had to cut the record ID list short. Platform Info holds `AsyncApexJobId`, `Phase`, `ExceptionType`, `DoesExceedJobScopeMaxLength`, `EventUuid`, and `ReplayId`.

### Flow Execution Errors

```
Screen flow <FlowApiName> failed at element <ElementApiName>: <ErrorMessage>
```

Platform Info holds `FlowApiName`, `FlowVersionId`, `ElementApiName`, `InterviewGuid`, `InterviewStartDate`, `InterviewStartedById`, and `EventDate`.

### Platform Status Alerts

```
<ServiceName>/<ComponentName> raised a <StatusType> alert: <Subject> (API error code <ApiErrorCode>)
```

Platform Info holds `ServiceName`, `ServiceJobId`, `ComponentName`, `SubComponentName`, `StatusType`, `ApiErrorCode`, `RelatedEventIdentifier`, `UserId`, `Username`, and `EventDate`.

Every alert is reported. Salesforce does not document the value set of `StatusType`, so there is no reliable way to tell an informational status from a failure; reporting everything and letting an org switch the source off is safer than a filter that silently drops real failures.

---

## Turning a Source Off

Each source is controlled by its own [Global Setting](Global-Config-Settings). The settings do not ship as records — reporting stays on until you create a record with the value `false`, which is what makes the feature work without an admin having to configure anything first.

| Global Setting API Name | Turns off |
|-------------------------|-----------|
| `Diagnostic_Event_Batch_Apex_Error_Reporting_Enabled` | Reporting of `BatchApexErrorEvent` |
| `Diagnostic_Event_Flow_Execution_Error_Reporting_Enabled` | Reporting of `FlowExecutionErrorEvent` |
| `Diagnostic_Event_Platform_Status_Alert_Reporting_Enabled` | Reporting of `PlatformStatusAlertEvent` |

To disable a source:

1. Go to **Setup → Custom Metadata Types → RFLIB Global Settings → Manage Records**.
2. Click **New** and set the **Label** and **RFLIB Global Setting Name** to the API name from the table above.
3. Set **Value** to `false` and save.

Any value other than `false` leaves the source enabled. There is no single switch that turns all three off at once, and there is no setting to change the severity — create all three records to opt out of the feature entirely.

---

## How It Works

Three platform event triggered Flows ship with the package and are **active** on install:

| Flow | Subscribes to | Calls |
|------|---------------|-------|
| `RFLIB Batch Apex Error Event Handler` | `BatchApexErrorEvent` | `rflib_BatchApexErrorEventAdapter` |
| `RFLIB Flow Execution Error Event Handler` | `FlowExecutionErrorEvent` | `rflib_FlowExecutionErrorEventAdapter` |
| `RFLIB Platform Status Alert Event Handler` | `PlatformStatusAlertEvent` | `rflib_PlatformStatusAlertEventAdapter` |

Each adapter is an invocable Apex class that normalizes the events it receives and hands them to `rflib_DiagnosticEventPublisher`, which builds the log events and publishes them with a **single** `EventBus.publish` call, no matter how many events (up to 2,000) the subscriber received in that invocation. That keeps the conversion inside the transaction's publish limit, which a regular `rflib_Logger` — one published event per statement — could not do. Constructing the events directly also preserves the Request ID of the failed transaction; a logger would stamp the Automated Process request that the subscriber itself runs under.

Failures are contained to the event that caused them. If a single diagnostic cannot be converted — an invalid Masking Rule regex, for instance — only that one is skipped and reported as an error log, and the rest of the batch is published as usual. A failing publish is absorbed as well, so an exception never reaches the subscriber, where it would stall the channel for every later event.

All subscriptions are Flow based, which means an admin can see them in Setup and extend them without writing code.

---

## Troubleshooting

**A batch job failed but no diagnostic appeared.** Confirm the batch class declares `Database.RaisesPlatformEvents` — without it Salesforce never publishes the event. Then check that no `Diagnostic_Event_Batch_Apex_Error_Reporting_Enabled` Global Setting is set to `false`, and that the `RFLIB Batch Apex Error Event Handler` Flow is active under **Setup → Flows**.

**Diagnostics show in the Log Monitor but not in the Archive.** Archiving is governed by the `Archive Log Level` [Logger Setting](Logger-Settings), which defaults to `NONE`; set it to any level between `INFO` and `FATAL`.

**Diagnostics started flooding a Slack, Teams, or Google Chat channel after the upgrade.** The diagnostics are reported at FATAL and therefore clear every notification threshold. Turn off the noisy source with its Global Setting, or raise the threshold for that channel in the Logger Settings.

**Platform status alerts look like routine chatter.** Salesforce does not distinguish informational alerts from failures in a documented way, so RFLIB reports all of them. Set `Diagnostic_Event_Platform_Status_Alert_Reporting_Enabled` to `false` if the source is not useful in your org.

---

## Related Topics

- [Getting Started with Logging](Getting-Started-with-Logging)
- [Ops Center Log Monitor](Ops-Center-Logging-Dashboard)
- [Log Archive](Log-Archive)
- [Global Config Settings](Global-Config-Settings)
