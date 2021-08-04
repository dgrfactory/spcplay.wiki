## Compatible Script700 support

The **Script700** is an auxiliary script of SPC700 used in Japan.  
Some songs (ex. puyopuyo, Furai no shiren) are not played simply by saving the SPC, because the SFC main CPU transfers additional data in real time.  
Script700 allows you to play these special SPCs by mimicking the main CPU instructions.

[KUROHANE Works](https://kurohane.net) has made a summary page for the list of known Script700.  
See also: [About special SPC](https://kurohane.net/spc) (in Japanese)

For coding Script700, provided an extension plugin for VSCode.  
This plug-in provides functions such as instruction highlighting.  
See also: [Script700 Helper](https://marketplace.visualstudio.com/items?itemName=dgrfactory.script700-helper)

## APU communication support using the parallel (LPT) port

Improved SNESAPU.DLL supports data transfer to SHVC-SOUND using the parallel port.  
Refer to the following pages for the electronic circuits for transfer.  
See also: [Snes APU on a PC](https://www.raphnet.net/electronique/snes_apu/snes_apu_en.php)

To transfer data, install "GiveIO" or "InpOut32" first, and call the SNESAPU APIs in the following order:
1. `void LoadSPCFile(void *pFile);`
   * *pFile*: Pointer of 66048 byte SPC file buffer
2. `u32 TransmitSPC(u32 addr);`
   * *addr*: Data address of parallel port (ex. 0x378)
   * **Result**: 0=Success, not 0=Failed

|Result|Cause|
|------|-----|
|-1|Not installed GiveIO or InpOut32.|
|-2|Not supported EPP/ECP mode.|
|-3|No space available for boot loader.|
|1 ~ 9|Failed reset SHVC-SOUND.|
|10 ~ 19<br>-10 ~ -19|Failed transfer memory loader.|
|20 ~ 29<br>-20 ~ -29|Failed transfer SPC buffer.|

## SPC module support on G.I.M.I.C

In Japan, there is Dojin hardware called [G.I.M.I.C](https://gimic.net) which operates a retro music chip and outputs high quality sound.  
This device with [GMC-SPC2 module](https://gimic.net/index.php?GMC-SPC2%E8%AA%AC%E6%98%8E) can output SFC music without the need for make electronic circuitry.  
The improved SNESAPU.DLL supports SPC playing using G.I.M.I.C and fast transfer.