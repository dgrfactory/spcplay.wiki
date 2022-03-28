## Keyboard shortcuts

|Key|Operation|
|---|---------|
|`Up` / `Down`|Select file in playlist|
|`Left` / `Right`|Change information indicator|
|`Shift`|Use another functions|
|`Enter`|Play selected file in playlist|
|`Ctrl+Enter`|Randomly select from playlist|
|`Ctrl+O`|Open any file|
|`Ctrl+S`|Save playlist to storage|
|`Ctrl+P`|Play / Pause|
|`Ctrl+R`|Restart|
|`Ctrl+T`|Stop|
|`Ctrl+Z`|Play previous file in playlist|
|`Ctrl+X`|Play opened/selected file|
|`Ctrl+C`|Pause|
|`Ctrl+V`|Stop|
|`Ctrl+B`|Play next file in playlist|
|`Ctrl+Up`|Move selected files up in playlist|
|`Ctrl+Down`|Move selected files down in playlist|
|`Ctrl+Left`|Speed down|
|`Ctrl+Right`|Speed up|
|`Ctrl+,(<)`|Set loop start position|
|`Ctrl+.(>)`|Set loop end position|
|`Ctrl+/`|Reset loop position|
|`Shift+Enter`|Randomly select from playlist|
|`Shift+Up`|Play previous file in playlist|
|`Shift+Down`|Play next file in playlist|
|`Shift+Left`|Seek backward|
|`Shift+Right`|Seek forward|
|`Alt+Up`|Move selected files up in playlist|
|`Alt+Down`|Move selected files down in playlist|
|`Alt+Left`|Volume down|
|`Alt+Right`|Volume up|
|`Insert`|Append file to playlist|
|`Shift+Insert`|Insert file to playlist|
|`Delete`|Delete selected file in playlist|
|`Ctrl+Delete`|Clear all files in playlist|
|`Pause/Break`|Change DEC / HEX (source number only)|
|`F1` ~ `F8`|Channel mask|
|`Ctrl+F1` ~ `Ctrl+F8`|Channel solo|
|`F9`|Toggle channel mask for all channels|
|`Ctrl+F9`|Reset channel mask for all channels|
|`ESC`|Minimize window|
|`0` (Numeric keypad)|Stop|
|`1` (Numeric keypad)|Slow down|
|`2` (Numeric keypad)|Play next file in playlist|
|`3` (Numeric keypad)|Speed up|
|`4` (Numeric keypad)|Seek backward|
|`5` (Numeric keypad)|Play / Pause|
|`6` (Numeric keypad)|Seek forward|
|`7` (Numeric keypad)|Decrease strength of stereo separator|
|`8` (Numeric keypad)|Play previous file in playlist|
|`9` (Numeric keypad)|Increase strength of stereo separator|
|`/` (Numeric keypad)|Decrease strength of echo feedback|
|`*` (Numeric keypad)|Increase strength of echo feedback|
|`-` (Numeric keypad)|Volume down|
|`+` (Numeric keypad)|Volume up|

## Mouse shortcuts

|Button|Operation|
|------|---------|
|`Right` button|Use another functions|
|`4th` / `5th` button|Change information indicator|

## Graphic indicator

![SNES SPC700 Player](https://dgrfactory.jp/img/spcplaye.png)

Mixer
* Green bar: Master volume (Left / Right)
* Orange bar: Echo volume (Left / Right)
* Cyan bar: Echo delay
* Red bar: Echo feedback
* Blue bar: Output level (Left / Right)

Channels
* Flags (EPN): Echo ON / Pitch modulation ON / Noise ON
* Green bar: Channel volume (Left / Right)
* Orange bar: Pitch
* Red bar: Envelope height
* Blue bar: Output level (Left / Right)

## How to change settings without closing menu

1. Highlight the items you want to select.
2. Click right button on mouse, or push space key.

## How to convert to .wav file

1. Open any SPC file.
2. Click the "STOP" button, so stop playing.
3. Click the "SAVE" button.
4. Select "WAVE sound (*.wav)" from "Files of type" pulldown.
5. Input any file name, and click the "Save" button.
6. Click "OK" button in confirmation dialog.

## What will change if turn on/off "SNES Echo/FIR Mathod" in "Expansion Flags"?

ON (Default in v2.19.0 or later):
* Echo processing is closer to the actual machine.
* FIR filter is processed in 16-bit.
* Writes the result of echo processing to 64KB RAM.

OFF:
* FIR filter is processed in 17-bit for higher sound quality.
* Prevents the sound from cracking when the volume becomes too loud during echo processing.

## Error codes

|Code|Cause|Solution|
|----|-----|--------|
|101|SNESAPU.DLL is broken|Please download again from [release page](https://github.com/dgrfactory/spcplay/releases).|
|102|Version mismatch|Please use same version of SPCPLAY.EXE and SNESAPU.DLL.|
|103|Version mismatch|Please use same version of SPCPLAY.EXE and SNESAPU.DLL.|
|104|SNESAPU.DLL is broken|Please download again from [release page](https://github.com/dgrfactory/spcplay/releases).|
|111|Cannot read SPCPLAY.EXE|Please execute storage error checking.|
|112|Cannot read SPCPLAY.EXE|Please execute storage error checking.|
|113|Cannot read SPCPLAY.EXE|Please execute storage error checking.|
|114|Cannot read SPCPLAY.EXE|Please execute storage error checking.|
|119|SPCPLAY.EXE is broken|Please download again from [release page](https://github.com/dgrfactory/spcplay/releases).|
|121|Cannot read SNESAPU.DLL|Please execute storage error checking.|
|122|Cannot read SNESAPU.DLL|Please execute storage error checking.|
|123|Cannot read SNESAPU.DLL|Please execute storage error checking.|
|124|Cannot read SNESAPU.DLL|Please execute storage error checking.|
|129|SNESAPU.DLL is broken|Please download again from [release page](https://github.com/dgrfactory/spcplay/releases).|
|201|Cannot read SPC file|Please select a file again.|
|202|Cannot read SPC file|Please execute storage error checking.|
|203|SPC format error|Please select a different file.|
|251|Cannot write file|Please check storage write permissions.|
|252|Cannot write file|Please check storage write permissions.|
|302|Sound device is not ready|Please check the sound device is connected properly.|
|304|Sound device is busy|Please close other software.|
|306|Sound device driver is broken|Please restart computer or reinstall sound driver.|
|307|Unable to allocate memory|Please restart computer.|
|310|Unable to use direct transfer mode|Please restart computer.|
|332|Unable to use selected channels, bit, or sampling rate|Please change output settings.|
|335|Unable to async mode|Please restart computer or reinstall sound driver.|