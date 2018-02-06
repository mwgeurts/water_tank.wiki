Questions, issues and/or feature requests can be submitted by users to the [Issues Tracker](https://github.com/mwgeurts/water_tank/issues). Alternatively, email questions and/or requests to the author. Refer to the license file for a full description of the limitations on liability when using or this software or its components.

## Known Issues

No known issues exist at this time.

## Application Log

This application records key input parameters and results to a `log.txt` file using the `Event()` function. The log is the most important route to troubleshooting errors encountered by this application. Each new event is appended to this file.  The log is formatted as three tab-separated columns; the first contains the local date and time (YYYY-MM-DD hh:mm:ss format), the second is the event type, and the third is the event text.  The event types are listed in the following table:

| Event | Description |
|------------|-------------|
| INIT | The first event logged when the application is first initialized. Includes the application name, version, author, operating system, MATLAB version, Java version, and GPU card information (if available) |
| INFO | Most events are informative events, which occur during regular execution of the application code. |
| WARN | Warning events log unexpected but recoverable actions that occur during application execution. |
| ERROR | Error events are accompanied with a MATLAB exception getting thrown.  The contents of an error log event typically include the file trace captured by the function call `getReport(MException, 'extended', 'hyperlinks', 'off')` |
| UNIT | Unit testing events record additional information captured during automated unit testing. These events do not occur during typical application use. |
| CHCK | Check code events are recorded when Code Analyzer Messages are identified during the `checkcode()` unit test. |