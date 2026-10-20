The Management Console provides a centralized interface to manage operational settings and features for the Ops Center. It enhances the user experience by enabling efficient configuration and monitoring of RFLIB's components.

## Features

1. **Log Archive Alert**: A banner at the top of the console that surfaces recent WARN, ERROR, and FATAL log events stored in the Log Archive, so issues are visible the moment you open the Ops Center.
2. **Access Validation**: Easily identify which users do not have access to the Client Logging permission set, and who has access to the Ops Center.
3. **Application Event Archive Job Management**: Review and manage the scheduled job for the archiving of Application Events.
4. **Org Limits Monitoring**: Monitor real-time events and their statuses directly from the console.
5. **`autoproc` Permission Management**: Manage permission set assignments for Salesforce's `autoproc` user. 

## Accessing the Management Console

To access the Management Console, assign the `RFLIB - Ops Center Access` Permission Set (`rflib_Ops_Center_Access`) to relevant users. This ensures they have the appropriate level of access to manage settings within the Ops Center.

As of RFLIB 11.5, the permission set no longer lets users make changes they could not make in Setup. The components check the user's own permissions on the server:

| Component | Required permission |
|---|---|
| Ops Center Public Group Manager | The user's own right to change the group's membership in Setup. |
| Autoproc Permission Set Manager | `Assign Permission Sets` |
| Job Status for RFLIB Scheduled Jobs | None beyond the permission set, but only the RFLIB jobs and the classes listed in the `Ops_Center_Schedulable_Classes` [Global Setting](Global-Config-Settings) can be scheduled or deleted. |
| Logger Settings (tab) | Create, edit or delete access to the custom setting, granted by `Customize Application` or `Configure Custom Settings`. |

Users without the required permission still see the component, but the change fails with an error message.

## Log Archive Alert

At the top of the Management Console, the **Log Archive Alert** banner provides an at-a-glance summary of recent severe log activity drawn from the Log Archive Big Object (`rflib_Logs_Archive__b`). When one or more matching records exist, the banner shows a count per level (for example, *3 ERROR, 1 FATAL in the last 24 hours*) and links directly to the **Log Monitor** tab for investigation. The banner uses a red (error) theme when ERROR or FATAL events are present and a yellow (warning) theme otherwise. If no matching records exist, the banner stays hidden, and if the lookback window is too large to summarize fully, it shows an advisory so a real alert is never silently suppressed.

> **⚠️ Prerequisite — set the Archive Log Level.** The alert only reads from the Log Archive; it does **not** scan live Platform Events. For events to appear in the banner, the **Archive Log Level** in `rflib_Logger_Settings__c` (Logger Settings) must be set to a level that *encompasses* the levels the alert watches for. By default the alert looks for `WARN`, `ERROR`, and `FATAL`, so the **Archive Log Level** must be set to `WARN` (or lower) for all three to be captured. If, for example, the Archive Log Level is left at `ERROR`, only ERROR and FATAL events are written to the archive and the banner will never report WARN activity. Align the **Archive Log Level** with the alert's **Log Levels** property so nothing is silently missed. See [Logger Settings](Logger-Settings) and [Log Archive](Log-Archive) for details.

![Log Archive Alert](https://github.com/j-fischer/rflib/blob/master/screenshots/Management_Console_Log_Archive_Alert.png "Log Archive Alert")

The component (`rflibLogArchiveAlert`) is configurable through its App Builder properties:

| Property | Default | Description |
|---|---|---|
| **Lookback Hours** | `24` | How far back, in hours, to scan the Log Archive for matching events. |
| **Log Levels** | `WARN,ERROR,FATAL` | Comma-separated list of log levels that should trigger the alert. |

Because the component is generic, you can add it to any App Page with different settings — for example, a 1-hour ERROR/FATAL-only banner on an operations home page.

## UI Components Overview

![Management Console Overview](https://github.com/j-fischer/rflib/blob/master/screenshots/Management_Console_Overview.png "Management Console Overview")

1. **Users Who Do Not Have Client Logging Enabled**: Displays a list of users who currently do not have client-side logging enabled, including their email, phone, and profile information. This permission set should be assigned to all users. 
2. **Users Who Have Ops Center Access**: Lists users with access to the Ops Center. This section allows reviewing users with their associated profiles and contact details.

   Both lists use the **RFLIB User Permission Assignments** component. As of RFLIB 11.5 its pagination controls show the current page in a box where you can type a page number and press **Enter**, and a **Rows per page** selector (10, 25, 50 or 100). The component's `Default Page Size` attribute in the Lightning App Builder sets the rows shown when the page loads (default 25).
3. **Ops Center Public Group Manager**: Provides functionality to add or manage public group users for Ops Center-related activities. You can search for and add users. All Ops Center users that are not System Administrators should be assigned to this group in order to get access to the App Event Dashboard.
4. **Job Status for RFLIB Scheduled Jobs**: Displays the status of the Scheduled jobs, including next run time, CRON expression, and class name. This section also allows you to delete/(re)schedule the job. RFLIB's Jobs are:
   - **Application Event Archiver**: Archive application events by storing them in the Big Object.
   - **Application Event Archive Cleanup**: Delete records from the Application Events Archive Big Object. 
   - **Log Event Archive Cleanup**: Delete records from the Log Event Archive Big Object.
   - See [Getting Started with Application Events](Getting-Started-with-Logging) and the [Log Event Archive](Log-Archive) for more details.

5. **Event Usage Metrics**: 
   - **Hourly Published Platform Events**: Displays the count of published platform events out of the hourly limit.
   - **Daily Streaming API Events**: Tracks usage of streaming API events within the daily limit.
   - **Streaming API Concurrent Clients**: Monitors concurrent client connections for the streaming API.
   - **Daily API Requests**: Displays daily API requests out of the allocated limit.
   - **Single Emails**: Shows usage of single emails out of the total allowed quota.
6. **Big Object Counter**: Displays the number of records currently stored in the big objects. Does not auto-update, must be refreshed manually with **Count All** or the row-level **Refresh** action. Counting runs asynchronously and the result is delivered as an event, which the component listens for. Up to RFLIB 11.2 that subscription was lost when you switched to another Ops Center tab and back, leaving the counts stale until the page was reloaded; **as of 11.3 the subscription survives tab switches**, so a count started after switching tabs updates the table as expected.

![Big Object Counter](https://github.com/j-fischer/rflib/blob/master/screenshots/Management_Console_Big_Object_Counter.png "Management Console Big Object Counter")


## Autoproc Permission Set Manager

![Autoproc Permission Set Manager](https://github.com/j-fischer/rflib/blob/master/screenshots/Management_Console_autoproc%20Permission%20Set%20Manager.png "Autoproc Permission Set Manager")

This section allows administrators to assign specific permission sets to Salesforce's `autoproc` user. Use the dropdown to select a permission set and click **Assign**. This can be useful if the `autoproc` user requires special access permissions not implicitly granted by the platform.  

## Best Practices

- Regularly review log aggregation thresholds to optimize performance.
- Use Permission Management to streamline user roles and access within the Ops Center.
- Periodically audit custom settings to ensure alignment with organizational requirements.

## Components

Please note that all components are build generically, meaning that you can add them to your own App Pages with different configuration attributes and use them for other purposes in your org. Check out the Flexipage in App Builder or the source code for more details. 

As of RFLIB 11.5, the **RFLIB Apex Job Scheduler** component only schedules and deletes jobs for the RFLIB jobs listed above and for the classes in the `Ops_Center_Schedulable_Classes` [Global Setting](Global-Config-Settings). If you use the component for your own jobs, add their Apex class names to that setting as a comma-separated list. Otherwise the component shows an error naming the class that needs to be added.

---

For further details, refer to [Ops Center Overview](Ops-Center-Overview).