This page is mostly just my loose collection of notes.

# Widescreen HUD Mod for Metroid Prime 2: Echoes (GameCube)

FRME files sets the layouts of GUI elements, such as visor widgets and some menu layouts.

## Tools
  - [xchellx/three.js](https://github.com/xchellx/three.js)  
  A modified three.js editor that can read and display FRME from Metroid Prime 2.
  - [Dolphin Emulator](https://dolphin-emu.org/) ([Download](https://dolphin-emu.org/download/))  
  For extracting and building game ISOs  
  [AxioDL/nod](https://github.com/AxioDL/nod/) can be used for this purpose instead.  
  - [pupperuki/PakTool](https://github.com/pupperuki/PakTool) (Included inside the [16:9 HUD Mod package for Metroid Prime](https://wiki.dolphin-emu.org/index.php?title=Metroid_Prime_(GC)#16:9_HUD_Mod))  
  For extracting PAK files from Metroid Prime games.
  - [AxioDL/PrimeWorldEditor](https://github.com/AxioDL/PrimeWorldEditor)  
    Does lots of things, but for our case, it's useful for the included Tweak editor.
  - A Hex editor 

## Extracting FRME from PAK
The following instructions are for Windows. If you're using macOS or a Linux OS, you already know what you signed up for.

- Use Dolphin to copy GGuiSys.pak from the game's file system into an empty folder.  
  If you're interested in the Main Menu screen, you'll want to do this procedure with NoARAM.pak instead of GGuiSys.pak.
- Copy PakTool.exe and zlib1.dll from the [16:9 HUD Mod](https://wiki.dolphin-emu.org/index.php?title=Metroid_Prime_(GC)#16:9_HUD_Mod) into that folder.
- In a CMD window, run these commands to unpack the PAK and create a list file:  
    ```
    PakTool GGuiSys.pak
    ```  
    ```
    PakTool -d GGuiSys.pak
    ```  

You'll now have a new file called GGuiSys-pak.txt and a new folder called GGuiSys-pak with the relevant FRME, CMDL, TXTR, etc. files.

## Viewing and Editing FRME files
* Download and extract [xchellx/three.js](https://github.com/xchellx/three.js), then run editor.bat  
  You'll need to install [m3ng9i/ran](https://github.com/m3ng9i/ran) before you can use editor.bat
* Visit `http://127.0.0.1:8080/editor/` in Chrome of Firefox
* File -> Import, and then select the FRME file you wish to view
* When all of the models load, you can now select them by clicking on them directly in the view port or by selecting their name in the Scene tab of the right sidebar
* You can also edit the position, rotation, scaling, etc in the Object tab of the Scene sidebar
* To export the edited hex, Edit -> Get Basis and Translation
  A window will appear with the relevant hex data text that you can now edit into the FRME file with a hex-editor.  
  You can find info about the FRME file format at [FRME (File Format) - Retro Modding Wiki.htm](https://wiki.axiodl.com/w/FRME_(File_Format)).

## Rebuilding PAK from Extracted files
* In the folder from with GGuiSys-pak.txt and GGuiSys-pak, 
  in a CMD window, run  
  ```
  PakTool -ra mp2 GGuiSys
  ```  
The old GGuiSys.pak should now be overwritten with your changes.

You can use a tool to rebuild/edit the ISO with your new PAK, such as [NODTool](https://github.com/AxioDL/nod/) or GCRebuilder.


## Known Files
### GGuiSys.pak in G2ME01 (NTSC)
| File          | Comments      |
|---------------|---------------|
| 5ba5589a.FRME | Pause Menu
| 834e8fa4.FRME | Map Screen
| 88738d60.FRME | Morph Ball HUD (Exactly the same as in G2MP01 (PAL))
| e6f37215.FRME | Helmet overlay (Exactly the same as in G2MP01 (PAL))
| eef43aa1.FRME | Combat Visor, Dark Visor, Echo Visor
| f7ec0850.FRME | Scan Visor
| 82468e9f.FRME | **?** Popup/Alert Window, maybe
| d03cf057.FRME | **?** Popup/Alert Window, maybe
| d4540f2a.FRME | **?** Popup/Alert Window, maybe
| d9c941c9.FRME | **?** Popup/Alert Window, maybe
| ec2e235d.FRME | **?** Dark Visor Mask, maybe
| 16db2ff9.FRME | **?**
| 84f05cd4.FRME | **?**
| 9962a6f9.FRME | **?**
| b1ef98f1.FRME | **?**
| ba8b6bb6.FRME | **?**

### GGuiSys.pak in G2MP01 (PAL)
| File          | Comments      |
|---------------|---------------|
| 88738d60.FRME | Morph Ball HUD (Exactly the same as G2ME01 (NTSC))
| b5cf0c19.FRME | Combat Visor, Dark Visor, Echo Visor
| baf48d93.FRME | Map Screen
| d9d58fa5.FRME | Scan Visor
| e0bca226.FRME | Pause Menu
| e6f37215.FRME | Helmet Overlay (Exactly the same as G2ME01 (NTSC))
| 82468e9f.FRME | **?** Popup/Alert Window, maybe
| 977252cf.FRME | **?** Popup/Alert Window, maybe
| d03cf057.FRME | **?** Popup/Alert Window, maybe
| d9c941c9.FRME | **?** Popup/Alert Window, maybe
| ec2e235d.FRME | **?** Dark Visor Mask, maybe
| 16db2ff9.FRME | **?**
| 96bc9b7d.FRME | **?**
| 9962a6f9.FRME | **?**
| b1ef98f1.FRME | **?**
| ba8b6bb6.FRME | **?**

### Standard.ntwk (Tweaks) in G2ME01 (NTSC)
* **TweakGui: Misc: Unknown** (BallViewportYReduction)  
  ![image](https://github.com/Nystrata/EchoesWidescreenHUD/assets/15365192/3a9720e6-e9a7-45ae-bf6a-a37c527ba21b)

  


> [!TIP]
> To search for files, I tend to extract the PAK and then search through them with `grep`.  
> For example, to search for the FRME likely related to Morph Ball, I'd run `grep -r bomb` and it shows me 88738d60.FRME  
> ```sh
> $ grep -r bomb
> grep: 88738d60.FRME: binary file matches
> ```    