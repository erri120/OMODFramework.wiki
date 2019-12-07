## Settings

`FrameworkSettings` contain a number of settings you should set before doing anything.

| Variable | Default value | Description |
|---|---|---|
| `Version` | `"1.1.12"` | String representation of the simulated OBMM version  |
| `MajorVersion` | `1` | Major Version of OBMM |
| `MinorVersion` | `1` | Minor Version of OBMM |
| `BuildNumber` | `12` | Build Version of OBMM |
| `CurrentOMODVersion` | `4` | Current OMOD Version |
| `IgnoreVersionCheck` | `false` | Ignore the version check when loading the OMOD |
| `MaxMemoryStreamSize` | `67108864` | **DO NOT TOUCH THIS UNLESS YOU KNOW WHAT YOU'RE DOING** |
| `TempPath` | `Path.Combine(Path.GetTempPath(), "OMODFramework")` | Temp folder where all extracted files, compiled scripts and other temp files go |
| `DllPath` | `Assembly.GetExecutingAssembly().Location` | Path to the OMODFramework.dll, only used for script compilation |
| `CodeProgress` | `null` | Custom code progress class for displaying the progress of compression/decompression |
| `ScriptExecutionSettings` | `null` | Settings used for Script execution |
| `LoggingSettings` | `new LoggingSettings()` | Settings used logging |

I have included `MaxMemoryStreamSize` in this list because there are very special cases where you might have to change that.

`ScriptExecutionSettings` are settings only used script execution. The default value is `null` so remember to initialize this before script execution.

| Variable | Default value | Description |
|---|---|---|
| `EnableWarnings` | `true` | Enables/Disables warnings, **highly recommended to leave this on true** |
| `OblivionGamePath` | `""` | Absolute path to the Oblivion game folder, only needed when `PatchWithInterface` is set to `false` |
| `OblivionINIPath` | `""` | Absolute path to the `oblivion.ini` file, only needed when `ReadINIWithInterface` is set to `false` |
| `OblivionRendererInfoPath` | `""` | Absolute path to the `RendererInfo.txt` file, only needed when `ReadRendererInfoWithInterface` is set to `false` |
| `ReadINIWithInterface` | `true` | Decide if you want your script interface to handle ini reading, you need to set `OblivionINIPath` if this is `false` |
| `ReadRendererInfoWithInterface` | `true` | Decide if you want your script interface to handle the reading of the `RendererInfo.txt` file, you need to set `OblivionRendererInfoPath` if this is `false` |
| `HandleBSAsWithInterface` | `true` | Decide if you want your script interface to handle all BSA operations. If you set this to `false` than you need to call `Framework.LoadBSAs` before script execution and `Framework.ClearBSAs` after execution |
| `PatchWithInterface` | `true` | Decide if you want your script interface to handle the patching of data files, if this is set to `false` go to `UseSafePatching` and decide what method to use |
| `UseSafePatching` | `true` | Safe patching will create a patch folder in the oblivion data folder instead of overwriting files in the data folder |

`LoggingSettings` are settings for logging pretty much all events.

| Variable | Default value | Description |
|---|---|---|
| `UseLogger` | `false` | Enables/Disables all logging related functions |
| `LogToFile` | `true` | If you do not provide your own custom logger than setting this to `true` will make the framework use the internal `FileLogger` which writes all events to a file called `OMODFramework.log`. Should be set to `false` if you use your own logger  |
| `LowestLoggingLevel` | `LoggingLevel.INFO` | The lowest logging level, everything below will not be reported |
| `Logger` | custom internal [`FileLogger`](https://github.com/erri120/OMODFramework/blob/master/OMODFramework/Utils.cs#L37) | Here you can define you own [`ILogger`](https://github.com/erri120/OMODFramework/blob/master/OMODFramework/ILogger.cs). Do note that `ILogger.Init()` will be called the moment you set this! |

### BSA Handling

I've imported all functions from the original OBMM that handle the BSAs. Those are not tested and may or may not work. If you have a script that needs a file from a BSA than make sure to call `Framework.LoadBSAs` **before** script execution. This function will load all BSAs using the original methods and enables the extraction of BSA files from the script. **After** you are done with this framework, or after script execution, call `Framework.ClearBSAs` to clear and dispose of all loaded BSAs.
