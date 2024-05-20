# Getting Started with Logging in OmniStudio

## Overview

RFLIB Logging can be used in Salesforce OmniStudio's OmniScript and Integration Procedures. This enables continuous monitoring and troubleshooting of these tools in production environments, 24/7.

## Setup

OmniStudio is provided by Salesforce in several packages using different namespaces. Due to this, RFLIB does not include its Remote Action Apex class within the package. Instead, you need to manually create the `rflib_OmniStudioRemoteActions` and `rflib_OmniStudioRemoteActionsTest` classes provided below. **Be sure to replace the placeholder namespace "NS" in `rflib_OmniStudioRemoteActions` with the actual namespace of your installed package, such as "omnistudio" or "vlocity_ins."** For guidance on finding your namespace, refer to the Salesforce help page [here](https://help.salesforce.com/s/articleView?id=sf.os_viewing_the_namespace_and_version_of_the_omnistudio_vlocity_package.htm&type=5).

## Logging in Integration Procedures (IP)

Integration Procedures (IP) are the interface between guided experiences and your data. And since data is often at the center of any issues, it is critical to get insights into what is happening within your IPs during production. This is where RFLIB comes in, you can configure Remote Actions to send log messages to the framework. And since RFLIB maintains state within the transaction, anything that happens within the transaction of an IP will be logged. It is highly recommended to treat an IP like code, and log the input parameters, every path, and most importantly any errors. 

To create a log message within an IP, follow the steps below: 

1. Drag the `Remote Action` component into the Integration Procedure structure
2. Give it a name, i.e. "Log Invocation"
3. Set the Remote Class to `rflib_OmniStudioRemoteActions` and the Remote Method to `LogMessage`
4. Add Additional Input:
 * `context`: The common name for the log message that makes it easier to filter for in the dashboard. 
 * `level`: The log level such as DEBUG, INFO, WARN, ERROR, or FATAL.
 * `message`: The actual log message, which can include expressions.

It is recommended to also check the `Send Only Additional Input` checkbox. 

![OmniStudio IP Logging](https://github.com/j-fischer/rflib/blob/master/screenshots/OmniStudio_IP_Logging.png)

Using this approach with honor all `Logger Settings` configuration values that the framework comes with and set all automatically populated values on the log messages. 

## Logging in OmniScripts (OS)

Similar to integration procedures, you can log messages from OmniScripts (OS). However, at this time, every configured Remote Action will only log the configured message, not the stack. It is therefore critical to include as much state of the OmniScript as possible in the message to make the single message more meaningful. 

To add a log message to your script, follow the steps below:

1. Select the "Build" tab.
2. Drag the "Remote Action" component into your script layout. 
3. Give it a name, i.e. "Log Invocation"
4. Set the "Invoke Method" to `Fire and Forget`
5. Set the Remote Class to `rflib_OmniStudioRemoteActions` and the Remote Method to `LogMessage`

![OmniStudio OS Logging Properties](https://github.com/j-fischer/rflib/blob/master/screenshots/OmniStudio_OS_Logging_Properties.png)

6. Add Extra Payload:
 * `context`: The common name for the log message, i.e. the name of the OmniScript. 
 * `level`: The log level such as DEBUG, INFO, WARN, ERROR, or FATAL.
 * `message`: The actual log message, which can include expressions.

It is recommended to also check the `Send Only Extra Payload` checkbox. 

![OmniStudio OS Logging Payload](https://github.com/j-fischer/rflib/blob/master/screenshots/OmniStudio_OS_Logging_Payload.png)

## Application Events Logging

Application Events can be logged in OmniScript and in Integration Procedures using the Remote Action component. Keep in mind that those are less for investigations, but meant to be used for creating business insights. For example, issue an Application Event at the beginning of an OmniScript and at the end to determine how many times users started the OS but did not finish it. Application Events for errors is also a good option to make it easier to tracking purposes within the Application Event Dashboard. 

To send out an Application Event, follow below steps: 

1. Select the "Build" tab.
2. Drag the "Remote Action" component into your script layout. 
3. Give it a name, i.e. "My OS Start"
4. Set the "Invoke Method" to `Fire and Forget`
5. Set the Remote Class to `rflib_OmniStudioRemoteActions` and the Remote Method to `LogApplicationEvent`

![OmniStudio OS App Event Properties](https://github.com/j-fischer/rflib/blob/master/screenshots/OmniStudio_OS_AppEvent_Properties.png)

6. Add Extra Payload:
 * `context`: The common name for the log message, i.e. the name of the OmniScript. 
 * `level`: The log level such as DEBUG, INFO, WARN, ERROR, or FATAL.
 * `message`: The actual log message, which can include expressions.

It is recommended to also check the `Send Only Extra Payload` checkbox. 

![OmniStudio OS App Event Payload](https://github.com/j-fischer/rflib/blob/master/screenshots/OmniStudio_OS_AppEvent_Payload.png)

## Recommended Practices

The following bullets represent my thoughts on how to use RFLIB in OmniStudio. These are just suggestions and I would love to hear more ideas on how to better use the framework. Here are my thoughts:

* In OmniScripts, add an Application Event for the start and the finish of the script. This applies to sub script representing full processes as well
* In OmniScripts, add an Application Event before any steps displaying error pages
* In OmniScripts, log an ERROR message before any steps displaying error pages
* In Integration Procedures, log inputs specifically when coming from OmniScript at INFO level
* In Integration Procedures, log every condition path using the INFO level
* In Integration Procedures, log the result before returning it to the client
* In Integration Procedures, use try-catch in Integration Procedures and log ERROR messages within the catch block
* In Integration Procedures, use Application Events sparingly. If the IP returns data to an OS, it would be more valuable to log the Application Event on the OS side if needed. 

## RFLIB Classes

### `rflib_OmniStudioRemoteActions`

```apex
/*
 * Copyright (c) 2024 Johannes Fischer <fischer.jh@gmail.com>
 * All rights reserved.
 *
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted provided that the following conditions are met:
 *
 * 1. Redistributions of source code must retain the above copyright notice,
 *    this list of conditions and the following disclaimer.
 * 2. Redistributions in binary form must reproduce the above copyright
 *    notice, this list of conditions and the following disclaimer in the
 *    documentation and/or other materials provided with the distribution.
 * 3. Neither the name "RFLIB", the name of the copyright holder, nor the names of its
 *    contributors may be used to endorse or promote products derived from
 *    this software without specific prior written permission.
 *
 * THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
 * AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
 * IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
 * ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE
 * LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR
 * CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
 * SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
 * INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
 * CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
 * ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
 * POSSIBILITY OF SUCH DAMAGE.
 */
@SuppressWarnings('PMD.ClassNamingConventions')
global class rflib_OmniStudioRemoteActions implements System.Callable, NS.VlocityOpenInterface { // Replace NS with the namespace of your OmniStudio package
    @TestVisible
    private static rflib_LoggerFactory loggerFactory = rflib_LoggerUtil.getFactory();
    @TestVisible
    private static rflib_ApplicationEventLogger applicationEventLogger = rflib_LoggerUtil.getApplicationEventLogger();

    global Object call(String action, Map<String, Object> args) {
        Map<String, Object> input = (Map<String, Object>)args.get('input');
        Map<String, Object> output = (Map<String, Object>)args.get('output');
        Map<String, Object> options = (Map<String, Object>)args.get('options');
 
        return invokeMethod(action, input, output, options);
    }

    global Boolean invokeMethod(String methodName, Map<String,Object> input, Map<String,Object> output, Map<String,Object> option) {
        System.debug('*** Input Parameters *** ' + input);

        if (methodName == 'LogMessage') {
            logMessage(input);
        } else if (methodName == 'LogApplicationEvent') {
            logApplicationEvent(input);
        } else {
            output.put('errorMessage', 'Invalid method name: ' + methodName);
            return false;
        }

        return true;
    }

    private static void logMessage(Map<String,Object> input) {
        String context = (String)input.get('context');
        String logLevel = (String)input.get('level');
        String message = (String)input.get('message');
        List<String> args = parseArgs((String)input.get('args'));

        rflib_Logger logger = loggerFactory.createLogger(context);

        switch on logLevel.toUpperCase() {
            when 'FATAL' {
                logger.fatal(message, args);
            }
            when 'ERROR' {
                logger.error(message, args);
            }
            when 'WARN' {
                logger.warn(message, args);
            }
            when 'INFO' {
                logger.info(message, args);
            }
            when 'DEBUG' {
                logger.debug(message, args);
            }
            when else {
                logger.debug(message, args);
            }
        }
    }

    private static void logApplicationEvent(Map<String,Object> input) {
        String eventName = (String)input.get('eventName');
        String relatedRecordId = (String)input.get('relatedRecordId');
        String additionalDetails = (String)input.get('additionalDetails');

        applicationEventLogger.logApplicationEvent(eventName, relatedRecordId, additionalDetails);
    }

    private static List<String> parseArgs(String argsJson) {
        if (String.isNotBlank(argsJson)) {
            try {
                return (List<String>) JSON.deserialize(argsJson, List<String>.class);
            } catch (JSONException e) {
                System.debug('Failed to parse args JSON: ' + e.getMessage());
                return new List<String>();
            }
        }
        return new List<String>();
    }
}
```

### `rflib_OmniStudioRemoteActionsTest`

```apex
/*
 * Copyright (c) 2024 Johannes Fischer <fischer.jh@gmail.com>
 * All rights reserved.
 *
 * Redistribution and use in source and binary forms, with or without
 * modification, are permitted provided that the following conditions are met:
 *
 * 1. Redistributions of source code must retain the above copyright notice,
 *    this list of conditions and the following disclaimer.
 * 2. Redistributions in binary form must reproduce the above copyright
 *    notice, this list of conditions and the following disclaimer in the
 *    documentation and/or other materials provided with the distribution.
 * 3. Neither the name "RFLIB", the name of the copyright holder, nor the names of its
 *    contributors may be used to endorse or promote products derived from
 *    this software without specific prior written permission.
 *
 * THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
 * AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
 * IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
 * ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE
 * LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR
 * CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
 * SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
 * INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
 * CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
 * ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
 * POSSIBILITY OF SUCH DAMAGE.
 */
@IsTest
@SuppressWarnings('PMD.ClassNamingConventions')
private class rflib_OmniStudioRemoteActionsTest {

    private static final rflib_MockLoggerFactory loggerFactory = new rflib_MockLoggerFactory(rflib_LogLevel.DEBUG);
    private static final rflib_MockApplicationEventLogger applicationEventLogger = new rflib_MockApplicationEventLogger();

    static void setup() {
        rflib_OmniStudioRemoteActions.loggerFactory = loggerFactory;
        rflib_OmniStudioRemoteActions.applicationEventLogger = applicationEventLogger;
    }

    @IsTest
    private static void testLogMessage_Fatal() {
        runLogMessageTest('FATAL', 'FATAL');
    }
    
    @IsTest
    private static void testLogMessage_Error() {
        runLogMessageTest('ERROR', 'ERROR');
    }

    @IsTest
    private static void testLogMessage_Warn() {
        runLogMessageTest('WARN', 'WARN');
    }

    @IsTest
    private static void testLogMessage_Info() {
        runLogMessageTest('INFO', 'INFO');
    }

    @IsTest
    private static void testLogMessage_Debug() {
        runLogMessageTest('DEBUG', 'DEBUG');
    }

    @IsTest
    private static void testLogMessage_UnknownLogLevel() {
        runLogMessageTest('FOOBAR', 'DEBUG');
    }

    @IsTest
    private static void testLogApplicationEvent() {
        setup(); 

        rflib_MockApplicationEventLogger mockAppEventLogger = new rflib_MockApplicationEventLogger();
        rflib_OmniStudioRemoteActions.applicationEventLogger = mockAppEventLogger;

        String eventName = 'TestEvent';
        String relatedRecordId = '001xx000003DHP0';
        String additionalDetails = 'Additional details for the event';

        Map<String, Object> input = new Map<String, Object>{
            'eventName' => eventName,
            'relatedRecordId' => relatedRecordId,
            'additionalDetails' => additionalDetails
        };
        Map<String, Object> output = new Map<String, Object>();
        Map<String, Object> option = new Map<String, Object>();

        Test.startTest();
        rflib_OmniStudioRemoteActions controller = new rflib_OmniStudioRemoteActions();
        Boolean result = controller.invokeMethod('LogApplicationEvent', input, output, option);
        Test.stopTest();

        Assert.isTrue(result, 'Expected method to return true');
        Assert.isNull(output.get('errorMessage'), 'Expected no error message');
        Assert.areEqual(eventName, mockAppEventLogger.capturedEventName);
        Assert.areEqual(relatedRecordId, mockAppEventLogger.capturedRelatedRecordId);
        Assert.areEqual(additionalDetails, mockAppEventLogger.capturedAdditionalDetails);
    }

    @IsTest
    private static void testInvalidMethodName() {
        setup();

        Map<String, Object> input = new Map<String, Object>();
        Map<String, Object> output = new Map<String, Object>();
        Map<String, Object> option = new Map<String, Object>();

        Test.startTest();
        rflib_OmniStudioRemoteActions controller = new rflib_OmniStudioRemoteActions();
        Boolean result = controller.invokeMethod('InvalidMethod', input, output, option);
        Test.stopTest();

        Assert.isFalse(result, 'Expected method to return false');
        Assert.areEqual('Invalid method name: InvalidMethod', output.get('errorMessage'));
    }

    @IsTest
    private static void testCallMethod() {
        setup();

        String action = 'LogMessage';
        String context = 'TestContext';
        String logLevel = 'INFO';
        String message = 'This is a test log message';
        String argsJson = '["arg1", "arg2"]';

        Map<String, Object> input = new Map<String, Object>{
            'context' => context,
            'level' => logLevel,
            'message' => message,
            'args' => argsJson
        };
        Map<String, Object> output = new Map<String, Object>();
        Map<String, Object> options = new Map<String, Object>();

        Map<String, Object> args = new Map<String, Object>{
            'input' => input,
            'output' => output,
            'options' => options
        };

        Test.startTest();
        rflib_OmniStudioRemoteActions controller = new rflib_OmniStudioRemoteActions();
        Object result = controller.call(action, args);
        Test.stopTest();

        Assert.isTrue((Boolean)result, 'Expected method to return true');
        Assert.isNull(output.get('errorMessage'), 'Expected no error message');
        Assert.isTrue(loggerFactory.debugLogCapture.containsInAnyMessage(logLevel), 'debugLogger did not contain ' + logLevel + ' message');
    }


    private static void runLogMessageTest(String logLevel, String expectedLogLevel) {
        setup();
        
        String context = 'TestContext';
        String message = 'This is a test log message';
        String argsJson = '["arg1", "arg2"]';

        Map<String, Object> input = new Map<String, Object>{
            'context' => context,
            'level' => logLevel,
            'message' => message,
            'args' => argsJson
        };
        Map<String, Object> output = new Map<String, Object>();
        Map<String, Object> option = new Map<String, Object>();

        Test.startTest();
        rflib_OmniStudioRemoteActions controller = new rflib_OmniStudioRemoteActions();
        Boolean result = controller.invokeMethod('LogMessage', input, output, option);
        Test.stopTest();

        Assert.isTrue(result, 'Expected method to return true');
        Assert.isNull(output.get('errorMessage'), 'Expected no error message');
        Assert.isTrue(loggerFactory.debugLogCapture.containsInAnyMessage(expectedLogLevel), 'debugLogger did not contain ' + expectedLogLevel + ' message'); 
    }
}
```