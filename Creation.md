## OMOD Creation

I have no idea why you would want to create a new `.omod` file unless you are me and need some files to unit test with. I highly discourage you to continue reading this and use the new FOMOD format for mod installation scripts. I have included the creation since it was very easy to implement and made my unit testing very easy.

### `OMODCreationOptions`

| Field | Required |
|---|---|
| `Name` | :heavy_check_mark: |
| `Author` | :heavy_check_mark: |
| `Description` | :heavy_check_mark: |
| `Email` | :x: |
| `Website` | :x: |
| `Image` | :x: |
| `Readme` | :x: |
| `Script` | :x: |
| `MajorVersion` | :heavy_check_mark: |
| `MinorVersion` | :heavy_check_mark: |
| `BuildVersion` | :x: |
| `CompressionType` | :heavy_check_mark: |
| `DataFileCompressionLevel` | :heavy_check_mark: |
| `OMODCompressionLevel` | :heavy_check_mark: |
| `ESPs` | :x: |
| `ESPPaths` | :x: |
| `DataFiles` | :heavy_check_mark: |
| `DataFilePaths` | :heavy_check_mark: |

### Example

```cSharp
var ops = new OMODCreationOptions
{
    Name = "Something",
    Author = "erri120",
    Email = "erri120@whyareyoudoingthis.com",
    Website = "https://github.com/erri120",
    Description = "The best OMOD you can find on the internet!",
    Image = "",
    MajorVersion = 6,
    MinorVersion = 6,
    BuildVersion = 6,
    CompressionType = CompressionType.SevenZip,
    DataFileCompressionLevel = CompressionLevel.Medium,
    OMODCompressionLevel = CompressionLevel.Medium,
    ESPs = new List<string>(0),
    ESPPaths = new List<string>(0),
    DataFiles = new List<string>
    {
        "something.txt",
        "nah.txt",
        "yay.txt"
    },
    DataFilePaths = new List<string>
    {
        "file.txt",
        "file2.txt",
        "text_files\\file3.txt"
    },
    Readme = "",
    Script = ""
};

OMOD.CreateOMOD(ops, "test.omod");
```

The most confusing part is probably the relationship between `DataFiles` and `DatFilePaths`. You see, in `DataFiles` you tell the framework **what** files to include. Those paths *should* be absolute. In `DataFilePaths` you tell the framework **where** those files go inside the data folder.

If you have a file at `C:\modding\MyMod\Files\texture.dds` and you want this file to go to `textures\ground.dds` than your `DataFiles` would contain the absolute path `C:\\modding\\MyMod\Files\\texture.dds`and `DataFilePaths` would contain `textures\\ground.dds` **at the same index as the absolute path in `DataFiles`**.
