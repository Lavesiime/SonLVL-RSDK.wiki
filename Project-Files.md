> [!NOTE]
> This is developer documentation! If you only plan on editing one of the existing pre-configured games (Sonic 1, Sonic CD, Sonic 2, Sonic Forever, or Sonic 2 Absolute), you can ignore this page entirely.

**Project Files** are files used by SonLVL-RSDK to define general information about a game, required for editing levels. They are simple INI files, and can be opened and edited with any text editor such as Notepad. A Project File is normally paired with an [object definition folder](../Object-Definitions), where both should be placed next to the game executable. Project Files only contain basic information, with most important information being pulled from the game files themselves.

Examples of Project Files can be found in the ["Project Files" folder](https://github.com/Lavesiime/SonLVL-RSDK/tree/master/Project%20Files) of the repository.

## EXEFile

The name of the decompilation executable file in the same folder. For example, if the decompilation EXE file is `RSDKv4_64.exe`, then the INI should have:
```ini
EXEFile=RSDKv4_64.exe
```

<details>
<summary>Advanced Information...</summary>
Ordinarily, it is recommended to keep the project file in the same folder as the game executable for simplicity's sake. However, if the game executable is in another path, `EXEFile` can also be either an absolute path, or a relative path based on the folder the project file is contained within. In this case, the Data file/folder will be read from the folder containing the game executable, while the object definitions will be loaded from the folder containing the project file. This can be useful in (niche) cases where you'd like to keep the two separate, such as if you've cloned the repository wish to test object definitions with your existing game installation.
</details>

## DataFile

The name of the RSDK Data archive in the same folder, normally just named `Data.rsdk`. If the specified file cannot be found, then SonLVL-RSDK will attempt to use a "Data" folder in the same location, instead.

For example, if the game is using a data archive file `Data.rsdk`, then the ini should contain the following:
```ini
DataFile=Data.rsdk
```

## RSDKVer

The Retro Engine version of the game being edited. Should be either `v3` (Sonic CD) or `v4` (Sonic 1 and Sonic 2). For example, if the game runs on Retro Engine v4, then the ini should contain:
```ini
RSDKVer=v4
```

## IsV5U

If the Data archive listed in the [DataFile](#DataFile) section is from Retro Engine v5U (aka Sonic Origins). Not necessary when using an extracted Data Folder. For example, if the file came from Sonic Origins, then the ini should contain:
```ini
IsV5U=true
```

Otherwise, if the field is not included or listed as `false`, it will be assumed that the Data file matches the engine version listed in [RSDKVer](#RSDKVer).