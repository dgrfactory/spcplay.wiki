# SNES SPC700 Player and improved SNESAPU.DLL

![SNES SPC700 Player](https://dgrfactory.jp/img/spcplaye.png)

## Overview
* The **SNES SPC700 Player** is a software for playing Super NES (SNES) music files (SPC) on your PC.
* Based on [SNESAPU.DLL](http://www.alpha-ii.com/) v2.0, which has a reputation for reproducibility and sound quality, it incorporates some of the features of the latest v3.0 and its own extensions.
* Supported compatible [[Script700|About-improved-SNESAPU.DLL#compatible-script700-support]], 32-bits float output, change pitch/speed, mute each chunnel, disable echo, fast seek, and other specific output options for SPC.
* No need to install a another runtime/framework, not save in system registry, simple and compact design.

## Download
* Please visit [release page](https://github.com/dgrfactory/spcplay/releases).

## Supported OS
* x86 Windows 2000, XP, Vista, 7, 8, 8.1, 10
* x64 Windows Vista, 7, 8, 8.1, 10
* Maybe also work on Linux with [Wine](https://www.winehq.org/) installed, but not guaranteed to.

## Documents
* [[How to use SNES SPC700 Player]]
* [[About improved SNESAPU.DLL]]

## How to build
### spcplay.exe (SNES SPC700 Player)
* Build commands:  
  * ⚠️Required software: dcc32 (Delphi6 UP2 RTL3)  
    I don't know how to do anything else build tools, please do it at your own risk.
    ```
    rc.exe /l 0x411 /fo spcplay.res /d "NDEBUG" spcplay.rc
    dcc32.exe spcplay.dpr
    ```

### snesapu.dll (SNES SPC700 Emulator)
* Forks from [Alpha-II Productions](https://www.alpha-ii.com/)  
* Build commands:  
  * ⚠️Required softwares: VC++ (VC++6 SP6), [nasm](https://www.nasm.us/) (Netwide Assembler)  
    I don't know how to do anything else build tools, please do it at your own risk.
    ```
    nasm.exe -D WIN32 -D STDCALL -O2 -w-macro-params -f win32 -o .\Release\SPC700.obj SPC700.asm
    nasm.exe -D WIN32 -D STDCALL -O2 -w-macro-params -f win32 -o .\Release\DSP.obj DSP.asm
    nasm.exe -D WIN32 -D STDCALL -O2 -w-macro-params -f win32 -o .\Release\APU.obj APU.asm
    rc.exe /l 0x411 /fo .\Release\version.res /d "NDEBUG" version.rc
    cl.exe @option\snesapu-cl.txt
    link.exe @option\snesapu-link.txt
    ```
  * For 3rd-party players:
    ```
    copy /y thirdparty\* .
      : (nasm, rc, cl)
    link.exe @option\snesapu-3rd-link.txt
    ```

### spccmd.exe (optional tool)
* Build commands:  
  * ⚠️Required software: dcc32 (Delphi6 UP2 RTL3)  
    I don't know how to do anything else build tools, please do it at your own risk.
    ```
    rc.exe /l 0x411 /fo spccmd.res /d "NDEBUG" spccmd.rc
    dcc32.exe spccmd.dpr
    ```

## FAQ
1. Sound stops suddenly while playing music.
   * SNES SPC700 Player stops playing to protect your ears and equipment in the event of an unexpected loud volume.
   * If you want to disable this behavior, lower the volume in the settings, or edit spcplay.ini.
     ```
     OPTION   0 : 4353
         ⬇️
     OPTION   0 : 2147488001
     (Add 2147483648 to the original value)
     ```
1. Window is too small on high-resolution display.
   * You can increase the window scale by 1.5 or 2 times by editing spcplay.ini.
     ```
     SCALE    0 : 100
         ⬇️
     SCALE    0 : 150
         or
     SCALE    0 : 200
     ```
1. Text displayed in indicator is corrupt.
   * You can change the font by editing spcplay.ini, please try specifying a name for the evenly spaced font.
     ```
     FONTNAME 3 : 
         ⬇️
     FONTNAME 3 : Lucida Console
     ```
1. Menu bar does not displayed in English.
   * Try editing spcplay.ini to force it to display in English.
     ```
     LANGUAGE 1 : 0
         ⬇️
     LANGUAGE 1 : 2
     ```
1. Is there a way to save music as a .wav file?
   * See also: [[How to convert to .wav file|How-to-use-SNES-SPC700-Player#how-to-convert-to-wav-file]]