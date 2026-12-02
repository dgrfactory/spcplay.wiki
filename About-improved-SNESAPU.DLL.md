## Features

The SNESAPU library published here is based on v2.0 by [Alpha-II Productions](https://www.alpha-ii.com), with various improvements, customizations, and some features ported from v3.0.  
While modern emulators can perfectly reproduce the actual device, SNESAPU is neither bit-perfect nor cycle-perfect, because it was implemented based on black-box testing.  
Instead, this library focuses on high-quality audio output and a wide range of customization options, making it particularly appealing to those who enjoy listening to SPC music.

* 32-bit floating-point processing in the DSP.
  * SNESAPU's DSP delivers sound quality that exceeds that of the actual device.
* Implementation in pure assembly code.
  * Floating-point calculation results are stable and unaffected by compiler implementations or versions.
* Prevents noise caused by continuous volume changes.
  * The song "Spirit of the Night" from "Secret of Mana" sounds exceptionally beautiful.
* Extensive DSP customization options.
  * Change speed/pitch, mute channels, disable echo/surround/FIR/pitch modulation, and more.
* 8-point Sinc/Band-limited Sinc interpolation.
  * Backported from v3.0, providing audio as clear as a CD without the muffled output of the actual device.
* Low-pass filter with the same cut-off frequency and noise generator as the actual device.
  * It improves compatibility with the actual device and gives the output an analog feel.
* [Script700](#compatible-script700-support) compatible functions.
  * For example, it can play SPC files from the "Puyo Puyo" series without applying a patch.
* Many other improvements and bug fixes.

## How to emulate

To emulate the SPC700 and DSP, call APIs of the SNESAPU in the following order:
1. `void SetAPUOpt(u32 mixType, u32 numChn, u32 bits, u32 rate, u32 inter, u32 opts);`
2. `void LoadSPCFile(void *pFile);`
   * *pFile* specifies the contents of the SPC file, not file name.
3. `void* EmuAPU(void *pBuf, u32 len, u8 type);`
   * To get more waveform data, call *EmuAPU* repeatedly.

Depending on your preferences, make additional calls to the following APIs:
* `void SetAPUSmpClk(u32 speed);`
* `void SetDSPAmp(u32 amp);`
* `void SetDSPEFBCT(s32 leak);`
* `void SetDSPPitch(u32 base);`
* `void SetDSPStereo(u32 sep);`

See [APU.h](https://github.com/dgrfactory/spcplay/blob/main/snesapu.dll/APU.h), [DSP.h](https://github.com/dgrfactory/spcplay/blob/main/snesapu.dll/DSP.h), and [SPC700.h](https://github.com/dgrfactory/spcplay/blob/main/snesapu.dll/SPC700.h) for a description of each API.

## Compatible Script700 support

**Script700** is an auxiliary script for the SPC700 widely used in Japan.  
Some songs (e.g., from the "Puyo Puyo" series, "RPG Tsukuru 2", and "Furai no Shiren") cannot be played simply by saving an SPC file, because the SNES main CPU transfers additional data in real time.  
By using Script700, these special SPCs can be played correctly by mimicking the main CPU's instructions.

To use Script700 in the SNES SPC700 Player, save the Script700 code to a file with the same name as the SPC file, and change the extension to `.700`.  
For example, if you want to apply Script700 to `sample.spc`, save the code in `sample.700`.  
If you want to apply Script700 to all SPC files in a folder at once, save the script in a file named `65816.700` instead.

Here is the script to enable correct playback for the "Puyo Puyo" series.  
Simply add this code to your `65816.700` file to play all compatible SPCs without any file patching.
```
        m       0       w0      ;Read value from port[0], copy to work[0]
:001    w       16661           ;Wait 16661 clocks
        a       #1      w0      ;Increment work[0]
        m       w0      0       ;Write value from work[0] to port[0]
        bra     001             ;Jump to :001
        e                       ;End of script
```

Many other scripts are available for specific games.  
[KUROHANE Works](https://kurohane.net) provides a summary page containing a list of known Script700 scripts.  
See also: [About special SPC](https://kurohane.net/spc) (in Japanese)

A VSCode extension is available for writing Script700 code.  
This extension provides features such as syntax highlighting.  
A summary of Script700 syntax is provided below, but please refer to the extension's help documentation for more details.  
See also: [Script700 Helper](https://marketplace.visualstudio.com/items?itemName=dgrfactory.script700-helper)

To use the Script700 with SNESAPU alone, use the following API:  
* `s32 SetScript700(void *pSource);`
   * *pSource* specifies the contents of the Script700 file, not file name.

### Script700 syntax

Script700 consists of three areas with different functions, which are divided by the `e` command.

```
; --- Script commands area ---
m   #0  0
e

; --- Extended commands area ---
m   20
e

; --- Data area ---
0007CBA380AD4E52
79A3C4E7BB524042
```

**Script commands area:**  
Each command in the "script commands area" executes the instruction in a different thread than SPC700.

Commands:
```
:[LABEL]                      ; Label (use with 'bxx' command)
w   [TIME]                    ; Wait (1/2048 kHz)
m   [SRC]   [DEST]            ; DEST = SRC
c   [CMP1]  [CMP2]            ; [CMP1] = CMP1, [CMP2] = CMP2
a   [VAL]   [SRC/DEST]        ; DEST = SRC  +  VAL
s   [VAL]   [SRC/DEST]        ; DEST = SRC  -  VAL
u   [VAL]   [SRC/DEST]        ; DEST = SRC  *  VAL
d   [VAL]   [SRC/DEST]        ; DEST = SRC  /  VAL (signed)
n   [VAL]   +   [SRC/DEST]    ; DEST = SRC  +  VAL
n   [VAL]   -   [SRC/DEST]    ; DEST = SRC  -  VAL
n   [VAL]   *   [SRC/DEST]    ; DEST = SRC  *  VAL
n   [VAL]   /   [SRC/DEST]    ; DEST = SRC  /  VAL (signed)
n   [VAL]   \   [SRC/DEST]    ; DEST = SRC  /  VAL (unsigned)
n   [VAL]   %   [SRC/DEST]    ; DEST = SRC MOD VAL (signed)
n   [VAL]   $   [SRC/DEST]    ; DEST = SRC MOD VAL (unsigned)
n   [VAL]   &   [SRC/DEST]    ; DEST = SRC AND VAL
n   [VAL]   |   [SRC/DEST]    ; DEST = SRC OR  VAL
n   [VAL]   ^   [SRC/DEST]    ; DEST = SRC XOR VAL
n   [VAL]   <   [SRC/DEST]    ; DEST = SRC <<  VAL
n   [VAL]   _   [SRC/DEST]    ; DEST = SRC >>  VAL (signed)
n   [VAL]   >   [SRC/DEST]    ; DEST = SRC >>  VAL (unsigned)
n   [SRC]   !   [DEST]        ; DEST = NOT SRC
bra (#)[LABEL],w[WORK]        ; Unconditional jump
beq (#)[LABEL],w[WORK]        ; Jump to label if [CMP1] == [CMP2]
bne (#)[LABEL],w[WORK]        ; Jump to label if [CMP1] != [CMP2]
bge (#)[LABEL],w[WORK]        ; Jump to label if [CMP1] <= [CMP2] (signed)
ble (#)[LABEL],w[WORK]        ; Jump to label if [CMP1] >= [CMP2] (signed)
bgt (#)[LABEL],w[WORK]        ; Jump to label if [CMP1] <  [CMP2] (signed)
blt (#)[LABEL],w[WORK]        ; Jump to label if [CMP1] >  [CMP2] (signed)
bcc (#)[LABEL],w[WORK]        ; Jump to label if [CMP1] <= [CMP2] (unsigned)
blo (#)[LABEL],w[WORK]        ; Jump to label if [CMP1] >= [CMP2] (unsigned)
bhi (#)[LABEL],w[WORK]        ; Jump to label if [CMP1] <  [CMP2] (unsigned)
bcs (#)[LABEL],w[WORK]        ; Jump to label if [CMP1] >  [CMP2] (unsigned)
r                             ; Jump to next to last called 'bxx'
r0                            ; Do not record the return destination of 'r' command
r1                            ; Record the return destination of 'r' command
f                             ; Flush SPC700 port writes
f0                            ; Temporarily disable writing to the SPC700 port
f1                            ; Resume writing to SPC700 port
wi  [PORT]                    ; Wait until SPC700 reads a port
wo  [PORT]                    ; Wait until SPC700 writes a port
bp  [RAM]                     ; Breakpoint in SPC700 processing
q                             ; Quit script
nop                           ; Do nothing (not even waiting)
```

Parameters (`[TIME],[SRC],[DEST],[CMP1],[CMP2],[VAL]`):
```
#[NUM]                        ; Literal number (32-bits)
i[PORT]                       ; SPC700 input port
o[PORT]                       ; SPC700 output port
w[WORK]                       ; User work memory (32-bits)
r[RAM]                        ; Address of Main RAM (8-bits)
rb[RAM]                       ; Address of Main RAM (8-bits)
rw[RAM]                       ; Address of Main RAM (16-bits)
rd[RAM]                       ; Address of Main RAM (32-bits)
x[XRAM]                       ; Address of memory for swapping between main and IPL (8-bits)
d[DATA]                       ; Address of data area (8-bits)
db[DATA]                      ; Address of data area (8-bits)
dw[DATA]                      ; Address of data area (16-bits)
dd[DATA]                      ; Address of data area (32-bits)
l[LABEL]                      ; Address of label
#?, i?, o?, w?, r?, ...       ; Process '?' part with value of [CMP1] or [CMP2]
```

**Extended commands area:**  
Each command in the "extended commands area" switches the processing for the DSP.

Commands:
```
m   [SOUND],!                 ; Mute a specific tone
c   [SOUND],!   [CHANGE]      ; Replace a specific sound (SOUND <- CHANGE)
d   [SOUND],!   [RATE]        ; Detune a specific tone
v   [SOUND],!   [VOLUME]      ; Change volume of a specific tone (x1 = 65536)
```

Parameters (`[SOUND],[CHANGE]`):
```
0-255                         ; Tone number
vl                            ; Main left volume  (v command only)
vr                            ; Main right volume (v command only)
el                            ; Echo left volume  (v command only)
er                            ; Echo right volume (v command only)
l                             ; vl + el           (v command only)
r                             ; vr + er           (v command only)
lr                            ; l  + r            (v command only)
```

## APU communication support using parallel (LPT) port

\*\* *Although this is now an obsolete method, and parallel ports are not found on most modern computers, you can still try it if you have the necessary hardware.* \*\*

This improved version of SNESAPU.DLL supports data transfer to the SHVC-SOUND unit via a parallel port.  
Please refer to the following pages for the required schematic and wiring diagrams.  
See also: [Snes APU on a PC](https://www.raphnet.net/electronique/snes_apu/snes_apu_en.php)

To transfer data, install "GiveIO" or "InpOut32" first, and call APIs of the SNESAPU in the following order:
1. `void LoadSPCFile(void *pFile);`
   * *pFile* specifies the contents of the SPC file, not file name.
2. `s32 TransmitSPC(u32 addr);`
   * *addr* specifies the data address of parallel port. (ex. 0x378)
   * **Result**:
     * 0 = Successful transfer
     * not 0 = Failed, see below for the meaning of the numbers.

|Result|Cause|
|------|-----|
|-1|Not installed GiveIO or InpOut32.|
|-2|Not supported EPP/ECP mode.|
|-3|No space available for boot loader.|
|1-9|Failed reset SHVC-SOUND.|
|10-19, -10 to -19|Failed transfer memory loader.|
|20-29, -20 to -29|Failed transfer SPC buffer.|

## SPC module support on G.I.M.I.C

\*\* *Sadly, G.I.M.I.C production has ended in 2024 summer.* \*\*

In Japan, there is an indie hardware project called [G.I.M.I.C](https://gimic.jp), which controls retro music chips to output high-quality sound.  

This device, when equipped with the [GMC-SPC2 module](https://gimic.jp/index.php?GMC-SPC2%E8%AA%AC%E6%98%8E), can output authentic SNES audio.  
Furthermore, it supports optical output, allowing for lossless digital audio extraction directly from the SNES sound source.

This improved version of SNESAPU.DLL supports SPC playback via G.I.M.I.C with high-speed data transfer.  
The transfer time is approximately 1.7 seconds, as a unique boot code increases the transfer speed threefold.  
Since the memory used for echo processing is cleared to zero in advance, sudden loud bursts of noise are prevented at the beginning of playback.