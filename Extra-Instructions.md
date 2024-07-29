This page is for optional extra details.  
For main instructions, see https://github.com/Nystrata/EchoesWidescreenHUD/blob/main/README.md

## Patching the game for not Windows
* **For Not Windows**
  * Extract the game files (You can use [NODTool](https://github.com/AxioDL/nod), Dolphin, or any app that can extract the full game filesystem and rebuild it.)
  * Use a vcdiff xdelta3 patcher to patch GGuiSys.pak and Standard.ntwk in the game files with this mod's vdiff files: 
    * `vcdiff/GGuiSys.pak.vcdiff` patches `files/GGuiSys.pak`
    * `vcdiff/Standard.ntwk.vcdiff` patches `files/Standard.ntwk`

  * Replace the original game's GGuiSys.pak and Standard.ntwk with the newly patched files
  * Rebuild the ISO (Or start the game directly from extracted files if using Dolphin (File -> Open, browse for sys/main.dol))

## Widescreen for Dolphin: Gecko Code Method 
  (NTSC version only)  
  In Dolphin, choose Force 16:9 for the Aspect Ratio (Options -> Graphics Settings -> General -> Aspect Ratio)   
  Right-click the Metroid Prime 2: Echoes in the game list, click Properties, and apply the code to the Gecko Codes tab.  
  
  This widescreen code is for the NTSC copy of the game:  
  (Taken from [Dolphin Emulator Wiki](https://wiki.dolphin-emu.org/index.php?title=Metroid_Prime_2:_Echoes_(GC)#16:9_Aspect_Ratio_Fix))
  ```
  $16:9 Widescreen [gamemasterplc] (NTSC Only)
  C230256C 00000002
  3DC04000 91C20000
  C3420000 00000000
  C236D684 00000004
  3DC03FAA 61CEAAAB
  91C20000 C2620000
  ED330272 ED6A4824
  60000000 00000000
  ```  
  **Make sure Widescreen Hack is *disabled* in Dolphin when using this code!**  
  To disable Widescreen Hack, go to Options -> Graphics Settings -> Enhancements -> Uncheck Widescreen Hack