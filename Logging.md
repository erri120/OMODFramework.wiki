## Logging

Logging can be enabled/disabled from the `LoggingSettings` (see [[Settings]]).

### Logging levels

```cSharp
public enum LoggingLevel { SCRIPT, DEBUG, INFO, WARNING, ERROR }
```

| Value | Order | Description |
|---|---|---|
| `SCRIPT` | 0 | Only called during script execution. This will report **every** script function being called. |
| `DEBUG` | 1 | Debug information, reports before internal functions get called to help you debug a problem |
| `INFO` | 2 | Simple information regarding what step the Framework is |
| `WARN` | 3 | Warnings, mostly from the `Warn` script function or when something, non essential, is null or empty |
| `ERROR` | 4 | Only called when either the script failed to compile or when `FatalError` gets called |

### Example log file

In this example the `LoggingLevel` was set to `SCRIPT` and the internal `FileLogger` was used:

```
[13:30:22:141][INFO]: FileLogger started
[13:30:22:196][INFO]: Loading OMOD from DarNified UI 1.3.2.omod...
[13:30:22:197][DEBUG]: Parsing config file from OMOD
[13:30:22:228][DEBUG]: Extracting config from OMOD
[13:30:22:240][DEBUG]: Extracting data.crc from OMOD
[13:30:22:302][DEBUG]: Closing internal mod file and image
[13:30:22:304][DEBUG]: Finished parsing of the config file
[13:30:22:319][DEBUG]: Extracting data.crc from OMOD
[13:30:22:321][DEBUG]: Extracting data from OMOD
[13:30:22:334][DEBUG]: Decompressing archive with SevenZip...
[13:30:25:982][DEBUG]: Decompressing finished
[13:30:25:983][DEBUG]: Extracting script from OMOD
[13:30:25:985][INFO]: Starting script execution...
[13:30:25:986][DEBUG]: ScriptType is CSharp
[13:30:25:994][DEBUG]: Starting compilation...
[13:30:26:133][INFO]: Compilation finished with 0 Warnings and 0 Errors
[13:30:26:173][SCRIPT]: GetOBMMVersion got called
[13:30:26:174][SCRIPT]: DontInstallAnyDataFiles got called
[13:30:26:175][SCRIPT]: DontInstallAnyPlugins got called
[13:30:26:178][SCRIPT]: GetActiveEspNames got called
[13:30:26:190][SCRIPT]: CreateCustomDialog got called
[13:30:30:680][SCRIPT]: CreateCustomDialog got called
[13:30:30:687][SCRIPT]: ReadDataFile got called
[13:30:30:691][SCRIPT]: ReadDataFile got called
[13:30:30:692][SCRIPT]: ReadDataFile got called
[13:30:30:694][SCRIPT]: ReadDataFile got called
[13:30:30:695][SCRIPT]: ReadDataFile got called
[13:30:30:696][SCRIPT]: ReadDataFile got called
[13:30:30:697][SCRIPT]: ReadDataFile got called
[13:30:30:700][SCRIPT]: ReadDataFile got called
[13:30:31:952][SCRIPT]: FatalError got called
[13:30:31:955][ERROR]: Script called FatalError!
[13:30:31:956][INFO]: Finished script execution
```
