## Extraction

(before reading this, check the [[Settings]] page)

Before extracting an `.omod` file, you need to create a new `OMOD`:

```cSharp
var omod = new OMOD("");
```

This takes the path to the `.omod` file and will error if the file is not found. You can than call `omod.GetDataFiles()` and or `omod.GetPlugins()` depending on what you need.

Do note that not all OMODs contain plugins but every OMOD contains data files!

The files will get extracted and the return value of `OMOD.GetDataFiles()` and `OMOD.GetPlugins()` is the absolute path to the directory where the files are. Those directories **will** be in the `Framework.Settings.TempPath`.

### Examples

#### Basic

```cSharp
var omod = new OMOD("file.omod");

var data = omod.GetDataFiles();
var plugins = omod.GetPlugins();
```

#### With custom temp folder

```cSharp
// this will set the path to a folder within the current directory 
Framework.Settings.TempPath = Path.Combine(Path.GetDirectoryName(Assembly.GetExecutingAssembly().Location), "some_folder");

// do note that you may wanna clean the directory before using it
Framework.CleanTempDir(); // this utility function will clean the folder for you

var omod = new OMOD("file.omod");

var data = omod.GetDataFiles();
var plugins = omod.GetPlugins();
```

#### With custom progress indicator

If you have read the [[Settings]] page than you know that you can specify a custom progress class to be used. This class needs to inherit `OMODFramework.ICodeProgress` (**DO NOT USE `SevenZip.ICodeProgress`!**).

Custom class that will simply output the progress to the console.

```cSharp
public class CustomProgress : ICodeProgress
{
    private long _total;
    private bool _compressing;

    public void Init(long totalSize, bool compressing)
    {
        _total = totalSize;
        _compressing = compressing;
    }

    public void SetProgress(long inSize, long outSize)
    {
        Console.WriteLine(_compressing
                ? $"Compressing: {outSize} of {_total}"
                : $"Decompressing: {inSize} of {_total}");
    }

    public void Dispose() 
    {
        Console.WriteLine(_compressing 
                ? $"Compressing finished."
                : $"Decompressing finished.");
    }
}
```

```cSharp
Framework.Settings.CodeProgress = new CustomProgress();

var omod = new OMOD("file.omod");

var data = omod.GetDataFiles();
var plugins = omod.GetPlugins();
```