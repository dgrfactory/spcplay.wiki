## Features

The SNESAPU published here is based on version 2.0 of [Alpha-II Productions](https://www.alpha-ii.com) with various improvements and customizations.  
Some features are ported from version 3.0, however, in order to reduce maintenance costs and simplify, the functionality has been reduced compared to the official.

Includes:
* 8-point sinc interporation.
* Low-pass filter used in the actual APU.
* Same noise generation algorithm as in the actual APU.
* Additional DSP options.
  * BASS boost.
  * Surround canceller.
  * Disable pitch modulation, pitch bend, FIR, envelope, and noise.
* [Script700](#compatible-script700-support)/TimerTrick compatible.
* Data transfer to actual APU using external equipment.
* Switching context.

Excludes:
* Mixing routines with integer and MMX. (Using floating-point only)
* API to retrieve BRR-decoded waveforms.

## How to emulate

To emulate SPC700 and DSP, call the SNESAPU APIs in the following order:
1. `void SetAPUOpt(u32 mixType, u32 numChn, u32 bits, u32 rate, u32 inter, u32 opts);`
2. `void LoadSPCFile(void *pFile);`
3. `void* EmuAPU(void *pBuf, u32 len, u8 type);`

See [APU.h](https://github.com/dgrfactory/spcplay/blob/develop/snesapu.dll/APU.h) for a description of each API.

## Compatible Script700 support

The **Script700** is an auxiliary script of SPC700 used in Japan.  
Some songs (ex. PuyoPuyo series, RPG tsukuru 2, Furai no shiren, etc.) are not played simply by saving the SPC, because the SFC main CPU transfers additional data in real time.  
Script700 allows you to play these special SPCs by mimicking the main CPU instructions.

[KUROHANE Works](https://kurohane.net) has made a summary page for the list of known Script700.  
See also: [About special SPC](https://kurohane.net/spc) (in Japanese)

For using Script 700, save Script 700 code to a file with same name as the SPC file, and change extension to '700'.  
For example, if you want to apply Script700 to 'sample.spc', write the code in 'sample.700'.

For coding Script700, provided an extension plugin for VSCode.  
This plug-in provides functions such as instruction highlighting.  
See also: [Script700 Helper](https://marketplace.visualstudio.com/items?itemName=dgrfactory.script700-helper)

## APU communication support using the parallel (LPT) port

Improved SNESAPU.DLL supports data transfer to SHVC-SOUND using the parallel port.  
Refer to the following pages for the electronic circuits for transfer.  
See also: [Snes APU on a PC](https://www.raphnet.net/electronique/snes_apu/snes_apu_en.php)

To transfer data, install "GiveIO" or "InpOut32" first, and call the SNESAPU APIs in the following order:
1. `void LoadSPCFile(void *pFile);`
2. `s32 TransmitSPC(u32 addr);`
   * *addr*: Data address of parallel port. (ex. 0x378)
   * **Result**:
     * 0 = Successful transfer
     * not 0 = Failed, see below for the meaning of the numbers.

|Result|Cause|
|------|-----|
|-1|Not installed GiveIO or InpOut32.|
|-2|Not supported EPP/ECP mode.|
|-3|No space available for boot loader.|
|1 ~ 9|Failed reset SHVC-SOUND.|
|10 ~ 19<br>-10 ~ -19|Failed transfer memory loader.|
|20 ~ 29<br>-20 ~ -29|Failed transfer SPC buffer.|

## SPC module support on G.I.M.I.C

In Japan, there is Dojin hardware called [G.I.M.I.C](https://gimic.jp) which operates a retro music chip and outputs high quality sound.  
This device with [GMC-SPC2 module](https://gimic.jp/index.php?GMC-SPC2%E8%AA%AC%E6%98%8E) can output SFC music without the need for make electronic circuitry.

The improved SNESAPU.DLL supports SPC playing using G.I.M.I.C and fast transfer.  
The transfer time is about 1.7 seconds because the unique boot code increases the transfer capacity 3 times.