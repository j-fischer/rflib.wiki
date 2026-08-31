### Log Event Dashboard

The **rflibLogEventMonitor** page is the operator console for reviewing platform events emitted by the RFLIB logging framework. It combines live streaming, access to archived events, and a detailed viewer so that admins can investigate incidents without leaving Ops Center.

To enable the Ops Center application, assign the `Ops Center Access` permission set to users who should be able to monitor logs.

![Log Monitor Dashboard](https://github.com/j-fischer/rflib/blob/master/screenshots/Log_Monitor_Dashboard.gif 'Log Monitor Dashboard')

![Connection mode menu showing the Historic and New Messages option](https://github.com/j-fischer/rflib/blob/master/screenshots/Log_Monitor_Connection_Modes.png 'Connection modes')

#### Connection Modes and Log Sources

- **New Messages** – Subscribes to `/event/rflib_Log_Event__e` with the standard replay ID of `-1`. Use this when you only care about events emitted after you open the dashboard.
- **Historic and New Messages** – Uses replay ID `-2` so the component loads all retained events and keeps streaming in new ones. Pick this mode to view all log messages for the last 72 hours; the event list is cleared when you switch into it so you know everything is part of the replay.
- **Not Connected** – Unsubscribes from the event channel. The dashboard stays available for review, but you will not receive new log events until you choose another mode.
- **Archive** – Runs an Apex query against the long-term archive. This mode does not stream events; it populates the list with the archived results that match the optional start/end date filters. Switching to Archive or clicking **Query Archive** updates the list with the latest records. Note that only log events that were configured to be published to the Archive in the Logger Settings will be displayed in this view.

By default, the dashboard opens in **New Messages** mode. Set the `Log Monitor Default Connection` [Global Setting](https://github.com/j-fischer/rflib/wiki/Global-Config-Settings) (`Log_Monitor_Default_Connection`) to one of the mode labels above to have the Log Monitor open in a different mode for every user — useful if your team mostly works from the Archive or wants historic events on load. The value is matched case-insensitively, and an unrecognized value falls back to New Messages. The header stays blank for an instant while the setting is resolved so it never flashes the wrong mode before switching to the configured one.

Switching modes briefly shows a "Switching connection..." overlay while the previous subscription is torn down and the new one settles, so a mode change never looks like it silently did nothing.

![Archive mode with date filters and Query Archive button highlighted](https://github.com/j-fischer/rflib/blob/master/screenshots/Log_Monitor_Log_Archive.png 'Archive mode controls')

> **Performance Note**: In large organizations, the "Historic and New Messages" mode can take a considerable amount of time to load all messages from the last 72 hours and might hit governor limits. This mode is best suited for non-production orgs or during development. For production environments, especially with high log volumes, using the Log Archive mode is recommended as it provides better performance and reliability. See the `Archive Log Level` [Logger Setting](https://github.com/j-fischer/rflib/wiki/Global-Config-Settings) for more details on how to store logs in the archive.

#### Archive Utilities

- **Start Date / End Date inputs** – Available only in Archive mode. Use these to narrow the archive query window before pressing **Query Archive**.
- **Query Archive** – Re-runs the archive search. If the configured query limit is reached the component raises a toast so you can refine your filter.
- **Archive menu → Clear Archive** – Permanently deletes up to the oldest 50,000 archived records via `rflib_LogArchiveController.clearArchive`. Use cautiously; the modal confirmation explains the impact before the deletion runs. Note that manual deletion is not necessary if you have configured the Log Event Archive Cleanup job in the Management Console, which automatically maintains your archive based on your retention settings.

![Confirmation dialog displayed before clearing archived log events](https://github.com/j-fischer/rflib/blob/master/screenshots/Log_Archive_Clear.png 'Clear archive confirmation')

See the [Log Archive](https://github.com/j-fischer/rflib/wiki/Log-Archive) for more details.

#### Log Event List Filters

The log table lists Date, Created By, Request ID, Level, Context, and — since 11.3 — **Source**. The search row above the table lets you zero in on the events that matter before you open the viewer:

- **Created by** – Filters on the `CreatedById` stored with the event. Paste the 18-character User Id or a prefix to focus on a specific integration or automation user.
- **Request ID** – Accepts any portion of the Salesforce request identifier so you can align the event with Apex debug logs or platform trace sessions.
- **Context** – Matches the custom context string that your logging code supplies (for example, flow API names or integration job labels).
- **Level** – Narrows the list to a single log level (`ERROR`, `WARN`, `INFO`, etc.). Because the filter is case-sensitive, use the exact value emitted in your log statements.
- **Source** – Filters on the log source that produced the event (`Apex`, `Flow`, `LWC`, `Aura`, `OmniStudio`, or `Platform`). Enter `Platform` to isolate the Salesforce diagnostics reported by [Platform Diagnostics](https://github.com/j-fischer/rflib/wiki/Getting-Started-with-Platform-Diagnostics). The column and the filter were added in 11.3; records archived by earlier versions have no log source, so they show a blank Source and are excluded whenever the filter is set.
- **Log messages** – Searches inside the serialized message payload so you can spot keywords or error codes embedded in the log line.

![Left column filters and paginator controls](https://github.com/j-fischer/rflib/blob/master/screenshots/Log_Monitor_List_Filters.png 'List filters and pagination')

Type into one or more fields, then press **Enter** or click **Search** to apply the filters. Each search resets the paginator to the first page, and you can keep refining until you return an empty set. When you focus a field it expands for easier editing while the others collapse, helping you stay oriented when working through multiple filters.

#### Live View Controls

- **Mode Selector** – The button menu labelled with the current mode lets you switch among the connection options described above. A toast confirms the new status after each change.
- **Clear Logs** – Clears the in-memory event list without changing the active mode. Helpful if you want a clean slate while staying connected.
- **Toggle Panel** – The `utility:toggle_panel_left` icon hides the log list so you can dedicate the screen to the details panel. Clicking again restores the split view. The button is disabled until a log entry is selected.
- **Field Visibility menu** – The gear icon on the right toggles columns inside the detail viewer (date, log level, created by, request ID, context). Choices persist for the browser session thanks to `sessionStorage`.
- **Export to CSV** – Writes the currently filtered result set to a CSV file with the columns Date, Created By, Request ID, Level, Context, Source, and Log Messages. The Source column was added in 11.3; it is empty for archived records written by earlier versions. Log messages longer than 32,000 characters are cut from the beginning and marked with a `[TRUNCATED] ...` prefix, so the trailing exception detail is preserved.
- **Paginator** – Appears below the log list and supports first/previous/next/last navigation through the current result set.

![Log monitor header toolbar with toggle, clear logs, and settings buttons called out](https://github.com/j-fischer/rflib/blob/master/screenshots/Log_Monitor_Actions.png 'Toolbar actions')

#### Log Event Viewer Tabs and Actions

Selecting a row opens the **rflibLogEventViewer** on the right-hand side:

- **Download menu** – The download button exports the RFLIB log payload. When Apex debug logs are linked to the request ID they appear as additional entries in the menu; otherwise the viewer surfaces a disabled “No Debug Logs Available” option.
- **Log Event tab** – Shows created date, user context, the log source, and the formatted log messages. The field visibility settings mentioned above drive which metadata is shown inline.
- **Platform Info tab** – Displays key/value diagnostics gathered at emit time (for example, transaction context and org metadata) in a sortable-style table.
- **Stacktrace tab** – Surfaces the raw stacktrace captured with the event for quick root-cause review. Events without one — including records archived before 11.3, which did not store the stacktrace — report “No stacktrace available.”
- **Viewer actions** – Within the card header you can also close the viewer (returning to the “No Log Event Selected” card) or toggle fullscreen via the same panel toggle button.

![Log event viewer showing the Log Event tab with rich log message details](https://github.com/j-fischer/rflib/blob/master/screenshots/Log_Monitor_Event_Viewer.png 'Log Event tab')

![Platform Info tab displaying captured runtime metadata](https://github.com/j-fischer/rflib/blob/master/screenshots/Log_Viewer_Platform_Info.png 'Platform Info tab')

With these tools combined, the Log Event Dashboard provides both real-time and historical insight into your Salesforce transactions, allowing operators to pivot quickly between live incidents, archival research, and detailed debugging.
