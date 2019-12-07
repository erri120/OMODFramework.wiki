## Script Execution

_This is by far the most complex part of the entire Framework and one I am glad to have done._

In almost all popular OMODs I could find on the Nexus is a script. This script can be written in C#, Visual Basic, Python and in a custom obmm scripting language. This Framework currently only supports C#, VB and OBMM scripts. The old OBMM used [IronPython](https://ironpython.net/) for python compilation but I haven't looked into it, _yet_.

The only scripts I could find that are in C# are for [DarNified UI](https://www.nexusmods.com/oblivion/mods/10763) and it's dark counterpart [DarkUId DarN](https://www.nexusmods.com/oblivion/mods/11280/). The only reason where you'd use C# over OBMM script is when you need a custom installation form.

OBMM was a closed system. You could only install it directly inside the Oblivion folder and mods get installed directly into the data folder. With MO2 and Vortex being the mod manager of our time, this is of course not acceptable. This also meant that I had to not only rewrite all internal script functions but to create an interface so that you can provide functions that will be called during script execution.

The interface `OMODFramework.Scripting.IScriptFunctions` (**DO NOT USE `OblivionModManager.Scripting.IScriptFunctions`**) contains all functions that **can** be called. Since you are an intelligent person and have read the disclamer on the [[Home]] page about first reading the [[Settings]] page than you already know how to adjust the script execution.

There are some functions I want to explain before moving on:

---

```cSharp
void Warn(string msg);
```

You should always have `ScriptExecutionSettings.EnableWarnings` set to `true`. This is the only debugging information you have when executing OBMM scripts.

---

```cSharp
List<int> Select(List<string> items, string title, bool isMultiSelect, List<string> previews, List<string> descriptions);
```

Select is the most commonly used method of input and you will almost always find this at least once inside an OBMM script. The concept you have to wrap your head around is that of shared indices. **Do not** use a `foreach` loop for the items list, **do not** use some crazy LINQ extension. Use a simple `for (var i = 0; i < ...)` loop.

EG: when previews and descriptions are not empty than you will find the path of the preview images and the description of `items[i]` at `previews[i]` and `descriptions[i]`:

```cSharp
public List<int> Select(List<string> items, string title, bool isMultiSelect, List<string> previews, List<string> descriptions) {
    for (var i = 0; i < items.Count; i++) {
        var item = items[i];
        var previewImagePath = previews.Count > 0 ? previews[i] : "";
        var description = descriptions.Count > 0 ? descriptions[i] : "";
        // display, create a form or do whatever you want with that information
    }
    //...
}
```

The same is true for the return value. You need to return a `List<int>` containing the index of the selected items. If the user selected the first item than `return new List<int>{ 0 };`, if the user selected the third and forth items `return new List<int>{ 2, 3 };`.

---

```cSharp
bool DataFileExists(string path);
```

This looks simple, right? Just check if a file exists at `Path.Combine(OblivionDataFolder, path);`. Well you are not in the wrong but you have to think about how OBMM handled mods: OBMM installed all mods inside the data folder which means that if you have OMODs installed somewhere else, than you need to check if the file might exist there. This function is often called to check if the user has a specific DLC or if a specific mod is installed.

---

```cSharp
void Patch(string from, string to);
```

Often used in conjunction with `DataFileExists`, this function patches a file inside the data folder with one from the mod itself. Remember what I just said about `DataFileExists`? This file inside the data folder may be one from another mod. 

---

```cSharp
byte[] GetDataFileFromBSA(string file);
```

I have yet to see this function in action. Remember to check the [[Settings]] if you want the Framework to handle BSAs for you.

***

### Example:

Basic implemenation where everything is logged to the debug console and most things do not even return real values but simulated stuff.

```cSharp
internal class ScriptFunctions : IScriptFunctions
{
    public void Warn(string msg)
    {
        Debug.WriteLine($"[Warning]: {msg}");
    }

    public void Message(string msg)
    {
        Debug.WriteLine($"[Message]: {msg}");
    }

    public void Message(string msg, string title)
    {
        Debug.WriteLine($"[Message]: {title} - {msg}");
    }

    public List<int> Select(List<string> items, string title, bool isMultiSelect, List<string> previews, List<string> descriptions)
    {
        Debug.WriteLine($"[Select]: {title} multi: {isMultiSelect}");
        for (var i = 0; i < items.Count; i++)
        {
            var preview = previews?[i] != null ? previews[i] : "empty";
            var description = descriptions?[i] != null ? descriptions[i] : "empty";
            Debug.Write($"Items: {items[i]} | preview: {preview} | description: {description}");
        }
        return new List<int>{0};
    }

    public string InputString(string title, string initialText, bool useRTF)
    {
        Debug.WriteLine($"[InputString]: {title}, text: {initialText}, rtf: {useRTF}");
        return "Hello World";
    }

    public int DialogYesNo(string title)
    {
        Debug.WriteLine($"[DialogYesNo]: {title}");
        return 1;
    }

    public int DialogYesNo(string title, string message)
    {
        Debug.WriteLine($"[DialogYesNo]: {title} - {message}");
        return 1;
    }

    public void DisplayImage(string path, string title)
    {
        Debug.WriteLine($"[Image]: {title} - {path}");
    }

    public void DisplayText(string text, string title)
    {
        Debug.WriteLine($"[Text]: {title} - {text}");
    }

    public void Patch(string from, string to)
    {
        Debug.WriteLine($"[Patch]: {from} - {to}");
    }

    public string ReadOblivionINI(string section, string name)
    {
        Debug.WriteLine($"[ReadOblivionINI]: {section} - {name}");
        return "";
    }

    public string ReadRendererInfo(string name)
    {
        Debug.WriteLine($"[ReadRendererInfo]: {name}");
        return "";
    }

    public bool DataFileExists(string path)
    {
        Debug.WriteLine($"[DataFileExists]: {path}");
        return false;
    }

    public bool HasScriptExtender()
    {
        return true;
    }

    public bool HasGraphicsExtender()
    {
        return false;
    }

    public Version ScriptExtenderVersion()
    {
        return new Version(0, 0, 21, 4);
    }

    public Version GraphicsExtenderVersion()
    {
        return new Version("");
    }

    public Version OblivionVersion()
    {
        return new Version(1, 2, 416, 0);
    }

    public Version OBSEPluginVersion(string path)
    {
        return new Version(1,0,0,0);
    }

    public HashSet<ScriptESP> GetESPs()
    {
        return new HashSet<ScriptESP>
        {
            new ScriptESP
            {
                Active = true,
                Name = "test"
            }
        };
    }

    public HashSet<string> GetActiveOMODNames()
    {
        throw new NotImplementedException();
    }

    public byte[] ReadExistingDataFile(string file)
    {
        throw new NotImplementedException();
    }

    public byte[] GetDataFileFromBSA(string file)
    {
        throw new NotImplementedException();
    }

    public byte[] GetDataFileFromBSA(string bsa, string file)
    {
        throw new NotImplementedException();
    }
}
```

actual script execution is a one liner:

```cSharp
var omod = new OMOD("file.omod");

var scriptFunctions = new ScriptFunctions();

var srd = omod.RunScript(scriptFunctions); // check the overloads if you have already extract data and/or plugins!
```

You should check if `srd != null` and `!srd.CancelInstall`. 

Script Exeuction is now finished and hopefully successful but this does not mean we're done yet. `OMOD.RunScript(...)` returns `ScriptReturnData`. This special class holds all and I mean **all** information about what needs to be done next in its **rawest** form. You can either go through it yourself or use the `ScriptReturnData.Pretty(...)` function.

I highly suggest taking a look at the [source code](https://github.com/erri120/OMODFramework/blob/master/OMODFramework/Classes/Misc.cs#L254) for this class to see the 4 blocks.

Plugins and Data Files are seperated and come with their own bools `InstallAll*` and HashSets `Ignore*`, `Install*` and `Copy*`. Than we have load order stuff where you have information about what needs to be deactivated, what depends/conflicts on/with, what needs to load when and so on. The edits section has stuff like patching an ini or shader file, registering a new BSA, that sort of things.

The `ScriptReturnData.Pretty(...)` function will only clean up the first to blocks: Plugins and Data Files. If you do not want to use the function, take at least a look at how it works to understand what to do with the data.

If you do not use the pretty function, here are some tips on getting the files right:

- start with `InstallAll*`, this is a bool and will tell you if we want to install all data files/plugins
- `Install*` will contain all data files/plugins to be installed
- `Ignore*` should be checked after those two to remove the files that should be ignored from being installed, you often see a combination of `InstallAll*` to get all files into the list and than `Ignore*` to filter out some

Last: `Copy*`:
This gets it's own little sub section due to weird nature of it. `HashSet<ScriptCopyDataFile> Copy*` contains elements of the type `ScriptCopyDataFile`. It's a simple `struct` with just a `CopyFrom` and `CopyTo` field. It is important to understand that these files or rather those paths **do not leave the extraction folder**. Both `CopyFrom` and `CopyTo` will be inside the extracted data/plugins folder:

```cSharp
//...
var omod = new OMOD("file.omod");
var data = omod.GetDataFiles();
var plugin = omod.GetPlugins();
//...
srd.CopyPlugins.Do(p => {
    var from = Path.Combine(plugin, p.CopyFrom);
    var to = Path.Combine(plugin, p.CopyTo);
    //ofc check if the file already exists
    File.Copy(from, to);
});
```

(`Do` is just a custom extension: [source](https://github.com/erri120/OMODFramework/blob/master/OMODFramework/Utils.cs#L210))

After moving/copying the file around in the extraction folder, be sure to install the file! The `ScriptCopyDatFile.CopyTo` needs to be installed! Don't ask why this is a thing and why most authors use `Copy` instead of `Install` in their scripts.

Anyway, after you're done with `*Plugins`, do all of this again for `*Data`. Most OMODs are finished at this point but if you have complex scripts than go and check the load order and edits blocks.

This has been a long article so if you have any questions, be sure to go to my [Discord](https://discordapp.com/invite/vvyP2NM) and check the support channel.