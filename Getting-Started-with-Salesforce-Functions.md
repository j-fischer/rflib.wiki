> ## ⚠️ End of Life — Salesforce Functions support
>
> **Salesforce Functions reached end of life on 31 January 2025.** RFLIB's Functions integration is EOL accordingly:
>
> - **RFLIB npm `10.3` is the last release that targets Salesforce Functions.** It reads the `Functions_*` Logger Settings fields (`Functions_Log_Size__c`, `Functions_Compute_Log_Level__c`, `Functions_Server_Log_Level__c`) and uses the `rflib.createLogger(context, computeLogger, name)` signature documented on this page.
> - **From RFLIB npm `11.0.0` the Functions logger is removed.** The npm package is repurposed into a runtime-agnostic Node.js / Lightning Web Runtime (LWR) logger that reads the standard `Client_*` Logger Settings and takes an injected data adapter. The `Functions_*` Logger Settings fields are removed from the managed packages in that line.
>
> This page is retained as a reference for orgs still running Functions on RFLIB `10.3` or earlier. For new server-side logging, see **[Getting Started with the Node / LWR Logger](Getting-Started-with-the-Node-LWR-Logger)**.

Starting with version 3.1, RFLIB is available as an NPM package for use with Salesforce Functions supporting Javscript and TypeScript for NodeJS. 

### Installing RFLIB using NPM

In your Salesforce project repository, switch to the functions folder that you want to include RFLIB in, i.e. `functions/My_Function`. In the function's folder, execute the following commend:

```
npm install rflib --save
```

This will install RFLIB as a NodeJS dependency in the `node_modules` folder and add it to the `package.json` file. Make sure to commit the change to the package file. 

### Function Permission Set

As the [Salesforce Documentation](https://developer.salesforce.com/docs/platform/functions/guide/permissions.html) states: All deployed Functions invoked by an org use the "Functions" permission set in that org when making data requests.

For RFLIB to be able to retrieve the configuration settings and publish Log Events, the following permissions must be added to the `Functions` Permission Set:

* `Create` permission to the `Log Event` Platform Event object
* `Create` permission to the `Application Event Occurred Events` Platform Event object
* `Access` to the `Logger Settings` Custom Settings

### Logger Settings

Make sure to review the Logger Settings related to Salesforce Functions.

> These three `Functions_*` fields on `rflib_Logger_Settings__c` exist only in the RFLIB lines that support Functions (npm `10.3` and earlier). They were **removed from the managed packages in the RFLIB 11.0 line** and are documented here, rather than on the [Logger Settings](Logger-Settings) page, so that the live settings reference stays current. The Node / LWR logger that replaces this integration reads the standard `Client_*` fields instead — see [Getting Started with the Node / LWR Logger](Getting-Started-with-the-Node-LWR-Logger).

| **Setting** (field API name)                       | **What is it for?**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | **Default value**          |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------- | 
| Functions Log Size (`Functions_Log_Size__c`)                | Defines how many messages are cached in the node runtime. 100 messages should be sufficient. Even with larger strings, i.e. full payloads from server requests, I have never found it to impact performance.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | 100                        | 
| Functions Compute Log Level (`Functions_Compute_Log_Level__c`)       | Defines what log statements will be forwarded to the Compute Engine logger. These messages can be further processed [using the Function's logs](https://developer.salesforce.com/docs/platform/functions/guide/function-logging). This setting is configured for Production.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | DEBUG                      | 
| Functions Server Log Level (`Functions_Server_Log_Level__c`)        | Defines what log messages will trigger the creation of a Log Event platform event. Please note that this setting ignores the Log Event Reporting Level, which means that even if the client log level is of lower priority, it will still insert the platform event. Reducing this level in production can sometimes be helpful when diagnosing a specific issue. It is not recommended to set this value below WARN, at least not on a global scope. INFO is the lowest level for this setting that will be accepted, any lower levels (DEBUG, TRACE) will be interpreted as INFO.                                                                                                                                                                                                  | WARN                       | 

### Using RFLIB in Javascript

In your Functions `index.js` file, `import` the module at the top of the file and create a logger instance as outlined in the example below.

```
// index.js
import rflib from "rflib"; // Imports the module

// Note how the "logger" (Salesforce standard) was renamed to "computeLogger"
export default async function (event, context, computeLogger) { 
  const logger = rflib.createLogger(context, computeLogger, 'my-js-function-name'); // Create an RFLIB logger instance

  logger.info(`Invoked Function with payload ${JSON.stringify(event.data || {})}`);

  const appEventLogger = rflib.createApplicationEventLogger(context, computeLogger); // using NPM module RFLIB v5.0.1
  appEventLogger.logApplicationEvent('my-event-name', null /* relatedR