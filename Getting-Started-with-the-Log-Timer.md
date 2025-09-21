### Why use the Log Timer

RFLIB's Log Timer captures the time between calling `startLogTimer` and finishing with `done()`. When the elapsed time exceeds the threshold you provide, the logger writes a message at the level you choose (defaulting to WARN) so slow operations stand out alongside your other log events. If the work completes inside the threshold, the timer still records a TRACE entry, giving you consistent timing data for typical runs.

Consider adding a Log Timer when you want to:

- Track the performance of flow actions, Apex calls, Lightning handlers, or integration steps that are sensitive to latency.
- Spot regressions by comparing how long the same unit of work takes across releases, orgs, or user segments.
- Supply operations teams with concrete evidence for alerting, capacity planning, or problem investigations without building separate instrumentation.

Because the timer emits through the standard RFLIB logging pipeline, it automatically inherits your routing, masking, and archiving settings. You gain timing visibility without introducing a parallel telemetry system.

### Using the Log Timer in a Lightning Web Component

Import the log factory using the following import:

`import { createLogger, startLogTimer } from 'c/rflibLogger';`

Then declare a property in your module for the actual logger.

```
export default class MyModule extends LightningElement {

    logger = createLogger('MyModule');

    ...
}
```

Finally, start a Log Timer and mark it as done.

```
handleSomeEvent(event) {
    // The threshold is in milliseconds
    let logTimer = startLogTimer(this.logger, 750, 'handle some event timer', 'WARN' );

    //... more business logic

    logTimer.done(); // will check the time span between start and finish and log a statement with the duration
}
```

### Using the Log Timer in a Lightning Aura Component

Insert the logger factory and logger component into any Lightning Component, preferably at the top of the markup.

```
<c:rflibLogger aura:id="loggerFactory" />
<c:rflibLoggerCmp aura:id="logger" name="MyCustomContext" appendComponentId="false" />
```

Then retrieve the logger from your controller or helper code. Also retrieve the logger factory to start the Log Timer.

```
({
    doInit: function(component, event, helper) {
        var logger = component.find('logger');
        var loggerFactory = component.find('loggerFactory');

        var logTimer = loggerFactory.startLogTimer(logger, '300', 'Do Init');
        helper.callServerFunc(component, function(response) {
            // .. do something with response
            logTimer.done();
        });
    }
})
```

### Using the Log Timer in Apex

Create a logger in your Apex class using the following command:

`rflib_LogTimer logTimer = rflib_LoggerUtil.startLogTimer(LOGGER, 300, 'My Timer Name');`

Then execute your business logic, followed by completing the Log Timer.

`logTimer.done();`

It is best practice to call the `done()` method within a finally block. For example:

```
rflib_LogTimer logTimer = rflib_LoggerUtil.startLogTimer(LOGGER, 300, 'Handle Bot Request');
try {
    LOGGER.info('submit({0}, {1})', new Object[] { utterance, fileName});

    // some business logic here
} catch (Exception e) {
    LOGGER.fatal('Failed to handle bot submission', e);
    throw new AuraHandledException('Oops, something went wrong invoking that command');
} finally {
    logTimer.done();
}
```
