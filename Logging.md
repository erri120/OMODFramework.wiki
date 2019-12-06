## Logging

Logging can be enabled/disabled from the `LoggingSettings` (see [[Settings]]).

### Logging levels

```cSharp
public enum LoggingLevel { SCRIPT, DEBUG, INFO, WARNING, ERROR }
```

| Value | Order | Description |
|---|---|---|
| `SCRIPT` | 0 | Only called during script execution. This will report **ever** script function being called. |
| `DEBUG` | 1 | Debug information, reports before internal functions get called to help you debug a problem |
| `INFO` | 2 | Simple information regarding what step the Framework is |
| `WARN` | 3 | Warnings, mostly from the `Warn` script function or when something, non essential, is null or empty |
| `ERROR` | 4 | Only called when either the script failed to compile or when `FatalError` gets called |
