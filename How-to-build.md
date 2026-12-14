## Replace Variables

The following variable strings are included in codes:

|Variable String|Replacement String|Example|
|---|---|---|
|`$CAP_FILE_VER`|File version|`2.0.0.0`|
|`$CAP_PRODUCT_VER`|Product version|`2.0.0`|
|`$YEAR`|Current year|`2024`|

These variables are not automatically replaced, so please replace them manually.  
It is recommended to copy the files and automate the replacement process using a batch file.

## SPCPLAY.EXE

### Using Free Pascal (i386/x86 build)

*:: Target v2.20.1+ ::*

Required software for build:
* [Free Pascal](https://www.freepascal.org/) 3.2.2

Build commands:
```
windres.exe -l 0x411 -D "NDEBUG" -i spcplay.rc -o spcplay.res
fpc.exe -dFREEPASCAL -Pi386 -Twin32 -vewin -ospcplay.exe spcplay.dpr
strip.exe -s -x spcplay.exe
```

### Using Free Pascal (amd64/x64 build)

*:: Target v2.21.5+ ::*

Required software for build:
* [Free Pascal](https://www.freepascal.org/) 3.2.2

Build commands:
```
windres.exe -l 0x411 -D "NDEBUG" -i spcplay.rc -o spcplay.res
fpc.exe -dFREEPASCAL -Px86_64 -Twin64 -vewin -ospcplay.exe spcplay.dpr
strip.exe -s -x spcplay.exe
```

### Using Borland Delphi (i386/x86 build)

*:: Target v2.18.0 - v2.20.0 ::*

Required software for build:
* Borland Delphi 6 UP2 RTL3

Build commands:
```
brcc32.exe -l 0x411 -d "NDEBUG" -fo spcplay.res spcplay.rc
dcc32.exe spcplay.dpr
```

## SNESAPU.DLL

### Using Microsoft Visual C++ (i386/x86 build)

*:: Target v2.18.0+ ::*

Required software for build:
* Microsoft Visual C++ 6.0 Service Pack 6
* [Netwide Assembler](https://www.nasm.us/) 2.10.09 - 2.16.03

Build commands:
```
mkdir Release
nasm.exe -D WIN32 -D STDCALL -O2 -w-macro-params -f win32 -o Release\SPC700.obj SPC700.asm
nasm.exe -D WIN32 -D STDCALL -O2 -w-macro-params -f win32 -o Release\DSP.obj DSP.asm
nasm.exe -D WIN32 -D STDCALL -O2 -w-macro-params -f win32 -o Release\APU.obj APU.asm
rc.exe /l 0x411 /d "NDEBUG" /fo Release\version.res version.rc
cl.exe @option\snesapu-cl.txt
link.exe @option\snesapu-link.txt
```

### Using Free Pascal (amd64/x64 build)

*:: Target v2.21.4+ ::*

Required software for build:
* [Free Pascal](https://www.freepascal.org/) 3.2.2
* [Netwide Assembler](https://www.nasm.us/) 2.10.09 - 2.16.03

Build commands:
```
nasm.exe -D WIN64 -D WIN32 -O2 -w-macro-params -f win64 -o SPC700.obj SPC700.asm
nasm.exe -D WIN64 -D WIN32 -O2 -w-macro-params -f win64 -o DSP.obj DSP.asm
nasm.exe -D WIN64 -D WIN32 -O2 -w-macro-params -f win64 -o APU.obj APU.asm
windres.exe -l 0x411 -D "NDEBUG" -i version.rc -o version.res
fpc.exe -Px86_64 -Twin64 -vewin -osnesapu_x64.dll snesapu_x64.dpr
strip.exe -s -x snesapu_x64.dll
```

### If ERROR 104 occurs when started SPCPLAY

*:: Target v2.20.5 - v2.21.3 ::*

ERROR 104 is a memory map error.  
SPCPLAY has stopped SNESAPU operations for safety reasons.  
In this state, the address of a specific variable is invalid, which could lead to memory leaks and buffer overflows.  
Depending on your environment or build configuration, you may need to adjust the memory map.

**How to fix:** Edit the following in `DSP.asm`
```diff
-   resb    DSP_ALIGN                                                           ;Force page alignment
+   ALIGNB  256                                                                 ;Force page alignment
```

The builder may generate a map file.  
If `SNESAPU.map` file output to the `Release` folder after built, this will give you a hint.  
Build will be successful when the address of `_mix` ends with `00`.
```
 0002:00123300       _mix                       10130300     DSP.obj
            ⬆️                                       ⬆️
```