(don't mind this, just a wip page :D)

**Project Files** are files used by SonLVL-RSDK to define general information about a game, required for editing levels. They are simple INI files, and can be opened and edited with any text editor such as Notepad. Project files should be placed in the same folder as the game executable and Data file/folder. They only contain basic information, with most important information being pulled from the game files themselves.

- `EXEFile=[filename.exe]` - The name of the decompilation EXE file in the same folder.
- `DataFile=[Data.rsdk]` - The name of the Data archive in the same folder. If the file specified can't be found, then SonLVL will attempt to use a `Data` folder from the same folder the executable is in.
- `RSDKVer=[v3/v4]` - The RSDK version of the game being edited. Either "v3" (Sonic CD) or "v4" (Sonic 1/2).
- `IsV5U=[false/true]` - If the Data.rsdk archive being used is from version v5u (Sonic Origins). Not necessary when using a Data Folder.

Examples of Project Files can be found [in the "Project Files" folder](https://github.com/Lavesiime/SonLVL-RSDK/tree/master/Project%20Files) of the repository.