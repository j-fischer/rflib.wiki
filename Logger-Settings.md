# Logger Settings

Use the Ops Center app to control how the client and server loggers behave across orgs, profiles, and individual users. The table below lists every field, but the sections that follow walk through how to update values safely.

## Accessing the Logger Settings Tab

Launch the **Ops Center** Salesforce app and open the **Logger Settings** tab. The landing page shows the global defaults and any overrides configured.

![Logger Settings overview](https://github.com/j-fischer/rflib/blob/master/screenshots/Logger_Settings.PNG)

## Updating a Logger Setting
1. Select the row that represents the scope you want to change (for example, the org default or a profile-specific override) and click the button to the right to open the menu and select **Edit**.
2. In the dialog, update fields as per the valid values described in the table below. 
3. Click **Save** to apply the change immediately. The new value propagates to users on their next transaction for Apex or page fresh for the browser; no deployment is required.
4. If you need a brand-new override, click **New**, choose the scope, and then repeat the edit steps above.

![Logger Settings edit dialog](https://github.com/j-fischer/rflib/blob/master/screenshots/Logger_Settings_Edit_Dialog.PNG)

## Scope Tips
- Start with org-wide defaults, then introduce profile or user overrides sparingly to keep troubleshooting straightforward.
- Use temporary user-level overrides when debugging production issues; set a reminder to remove or relax the override once analysis is complete.

## Note for Community Users and Logger Settings

Salesforce does not allow custom settings to be directly created for users with a **Community User** profile. However, when using the **Logger Settings** tab within the Ops Center, administrators can assign a specific Logger Setting configuration to Community Users. This feature simplifies debugging portal-related issues by isolating log settings to the specific user profile without altering **Org-Wide** settings.

By targeting individual Community Users, administrators can prevent a surge of unnecessary log events that could otherwise impact overall **Org performance** and make log management more complex. This approach allows for precise troubleshooting without compromising system stability or increasing log noise across the entire org.

## Overview of all available Logger Setting

| **Setting**                       | **What is it for?**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | **Default value**          | **Recommended Sandbox Value**            | **Recommended Production Value** | **Since Version** |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------- | ---------------------------------------- | -------------------------------- | ----------------- |
| Client Log Size                   | Defines how many messages are cached in the browser. 100 messages are more than sufficient. It could easily be less. Even with larger strings, i.e. full payloads from server requests, I have never found it to impact performance.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | 100                        | 100                                      | 100                              | 1.0               |
| Client Console Log Level          | Defines what log statements will be printed to the Browser's developer console. These messages can be seen by any user if they open those tools. This setting is configured for development and testing in Sandboxes, and it is recommended to change the value for Production.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | DEBUG                      | DEBUG                                    | NONE                             | 1.0               |
| Client Server Log Level           | Defines what log messages will trigger a server request to send out a Log Event platform event. Please note that this setting ignores the Log Event Reporting Level, which means that even if the client log level is of lower priority, it will still trigger the platform event. Reducing this level in production can sometimes be helpful when diagnosing a specific issue. It is not recommended to set this value below WARN, at least not on a global scope.                                                                                           
[... omitted 0 of 28 lines ...]

