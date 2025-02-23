## About RE Engine archives:
RE Engine files are stored in .pak archives, these can be found in the root folder of a game.
\
`F:\SteamLibrary\steamapps\common\RESIDENT EVIL 4  BIOHAZARD RE4\re_chunk_000.pak`

Whenever an RE Engine game gets patched a new `.pak` archive is added to the root folder.
\
`F:\SteamLibrary\steamapps\common\RESIDENT EVIL 4  BIOHAZARD RE4\re_chunk_000.pak.patch_001.pak`

> [!note] 
Patch archives always have the most up to date version of a file, and it is required that you use those files otherwise you will get a black screen when trying to boot up a game.

DLC archives are stored in the `dlc` folder.
\
`F:\SteamLibrary\steamapps\common\RESIDENT EVIL 4  BIOHAZARD RE4\dlc\re_dlc_stm_2109300.pak`

## Extracting game files with RE Asset Library:
- Download the latest version of [RE Asset Library](https://github.com/NSACloud/RE-Asset-Library) from GitHub.
- Follow the video guide linked below:

[![](https://img.youtube.com/vi/jLM3wbEFANg/0.jpg)](https://www.youtube.com/watch?v=jLM3wbEFANg "Game File Extraction Using RE Asset Library")

## Extracting game files with RETool:
To dump the files from an archive you will need RETool and the corresponding file list. 

- Download the latest version of [RETool](https://www.fluffyquack.com/tools/REtool.rar) from Fluffy's website.
- Download the file list for the game you want to unpack from Ekey's "REE.PAK.Tool" [GitHub Repository](https://github.com/Ekey/REE.PAK.Tool).
\
Download via `Code > Download ZIP`, list files can be found in the `Projects` folder.
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/RETool/ree-retool-03.png" width="600" height="350">

- Extract `RETool.rar` anywhere on your PC.
- Copy the `.list` file in the RETool folder, now your RETool folder should look something like this:
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/RETool/ree-retool-01.png">

- Open `extract-pak.bat` in any text editor and change the `re2_pak_names_release.list` to the `.list` file you want to use.
> [!note]
> By default, `extract-pak.bat` has "-skipUnknowns" set which means it will not extract files with unknown filename. Remove this if you want those files extracted too.
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/RETool/ree-retool-02.png">

- Save your changes.
- Drag and drop the `.pak` archive from the game's folder onto `extract-pak.bat`
- Depending on the size of the archive and your HDD/SSD speed this process might take a while.
- Once the tool is done extracting you should see something like this:
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/RETool/ree-retool-04.png" width="800" height="400">

- The dumped files can be found in your RETool folder:
<img src="https://github.com/Modding-Haven/REEngine-Modding-Documentation/blob/main/images/RETool/ree-retool-05.png">
