## Overview
Platform events are currently stored for up to 72 hours, after which they are discarded. In addition, there are Governor limits with respect to the number of Platform Events that can be received by endpoints, which Log Monitor is one of them. This can have a significant impact on the environment, especially if Platform Events are actively in use. That's the reason why the Log Archive was introduced, it allows for events to be logged in a Big Object, which can then be queried for analysis using Log Monitor. 

![Log Monitor - Archive Mode](https://github.com/j-fischer/rflib/blob/master/screenshots/Log_Monitor_Log_Archive.png)

## Configuration

To activate writing log events to the archive, set the `Archive Log Level` to any level between `INFO` and `FATAL`. 

## Archived Fields

An archived record carries the date, the user, the Request ID, the log level, the context, the platform info, and the log messages of the original log event.

**Since RFLIB 11.3** it also carries two fields that previously only existed on the live Platform Event:

- **Log Source** – whether the log originated in `Apex`, `Flow`, `LWC`, `Aura`, `OmniStudio`, or `Platform` (see [Platform Diagnostics](https://github.com/j-fischer/rflib/wiki/Getting-Started-with-Platform-Diagnostics)). It is shown in the Log Monitor's **Source** column and can be searched with the matching filter.
- **Stacktrace** – the stacktrace captured with the event, so the viewer's Stacktrace tab is no longer empty in Archive mode.

Both fields are readable through the `RFLIB - Ops Center Access` and `RFLIB - Enable Client Logging` permission sets, and as of RFLIB 11.5 through `RFLIB - Big Object Explorer Access`.

The change is purely additive — the fields are optional and not part of the Big Object index, so upgrading preserves everything already archived. Big Objects cannot be updated after the fact, however, which means **records archived by earlier versions keep both values empty**. Those rows show a blank Source, are filtered out whenever the Source search field is set, and report “No stacktrace available.” in the viewer.

## Viewing Logs
In Log Monitor, switch the Connection Mode to "Archive" (1), which will automatically query and display all logs for the current day and render the additional controls. There can only be a maximum of 50,000 log records be displayed at a given time. Use the date-time fields in the title bar (2) to query a subset of the logs that are stored in the archive. 
If the start time is left blank, it will use the beginning of the current day. If the end time is left blank, it will use NOW as the end time for the query. 
Next, filter the logs using the the standard input fields (3) as one would do it with the traditional log modes. 

## Deleting Logs in the Archive

![Clear Log Archive](https://github.com/j-fischer/rflib/blob/master/screenshots/Log_Archive_Clear.png)

The logs in the archive persist, which is good for analytical purposes and investigations that require more than 72 hours of access to the logs. However, this also means that the log table can fill up over time and eventually hit the maximum records Governor limit, which would prevent new records from being written. The archived log records can be deleted in batches of 50,000 records at the time using the "Clear Archive" menu item (5) that can be found in the Gear button menu (4). 

After confirming the item, up to 50,000 records starting with the oldest record in the Big Object table will be deleted. 

**Please note, at this time there is no ability to reduce the number of records to be deleted or select a specific time frame for the deletion.** 