## Replace Variables

The following variable strings are included in codes:

|Variable String|Replacement String|Example|
|---|---|---|
|`$CAP_FILE_VER`|File version|`2.0.0.0`|
|`$CAP_PRODUCT_VER`|Product version|`2.0.0`|
|`$YEAR`|Current year|`2024`|
|`$DSP_ALIGN`|*(v2.20.5 - v2.21.3)* Align adjustment of DSP memory address<br>Details: [If ERROR 104 occurs when started SPCPLAY](#if-error-104-occurs-when-started-spcplay)|`0`|

These variables are not automatically replaced, so please replace them manually.  
It is recommended to copy the files and automate the replacement process using a batch file.

## SPCPLAY.EXE

### Using Free Pascal

*:: Target v2.20.1+ ::*

Required software for build:
* [Free Pascal](https://www.freepascal.org/) 3.2.2

Build commands:
```
windres.exe -l 0x411 -D "NDEBUG" -i spcplay.rc -o spcplay.res
fpc.exe -dFREEPASCAL -Pi386 -Twin32 -vewin -ospcplay.exe spcplay.dpr
strip.exe -s -x spcplay.exe
```

### Using Borland Delphi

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

### Using Free Pascal (amd64/x86_64 build)

*:: Target v2.21.4+ ::*

Required software for build:
* [Free Pascal](https://www.freepascal.org/) 3.2.2
* [Netwide Assembler](https://www.nasm.us/) 2.10.09 - 2.16.03

Build commands:
```
nasm.exe -D WIN64 -O2 -w-macro-params -f win64 -o SPC700.obj SPC700.asm
nasm.exe -D WIN64 -O2 -w-macro-params -f win64 -o DSP.obj DSP.asm
nasm.exe -D WIN64 -O2 -w-macro-params -f win64 -o APU.obj APU.asm
windres.exe -l 0x411 -D "NDEBUG" -i version.rc -o version.res
fpc.exe -Px86_64 -Twin64 -vewin -osnesapu_amd64.dll snesapu_amd64.dpr
strip.exe -s -x snesapu_amd64.dll
```

### If ERROR 104 occurs when started SPCPLAY

*:: Target v2.21.4+ ::*

A method has been found to enforce 256-byte alignment, so manual adjustments are expected to be unnecessary in future versions.  
If you would like to try this feature early, please modify the following section and build the project.

DSP.asm:
```diff
-   resb    DSP_ALIGN                                                           ;Force page alignment
+   ALIGN  256, DB  0                                                           ;Force page alignment
```

*:: Target v2.20.5 - v2.21.3 ::*

ERROR 104 is a memory map error. SPCPLAY has stopped SNESAPU operations for safety reasons.In this state, the address of a specific variable is invalid, which could lead to memory leaks and buffer overflows.Depending on your environment or build configuration, you may need to adjust the memory map.
ERROR 104 is a memory map error, SPCPLAY has stopped the operation of SNESAPU for safety reasons.  
In this state, the address to a certain variable is invalid, which could lead to memory-leak and buffer-overflow.  
Depending on the environment or builder state, you may need to adjust memory map.

How to fix:
1. Change `$DSP_ALIGN` variable to `0`, `64`, `128`, or `192`, and rebuild.
2. Change this value to other until the ERROR 104 does not occur.

The builder may generate a map file.  
If "SNESAPU.map" file output to the "Release" folder after built, this will give you a hint.  
Build will be successful when the address of "_mix" ends with `00`.
```
 0002:00123300       _mix                       10130300     DSP.obj
            ⬆️                                       ⬆️
```