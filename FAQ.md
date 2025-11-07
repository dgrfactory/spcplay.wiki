## Sound stops suddenly while playing music, but indicator appears to be working.

*:: Target v2.19.5+ ::*

SPCPLAY will stop playback to protect your ears and equipment in the event of unexpectedly loud volume.  
If you want to disable this behavior, lower volume in settings, or edit SPCPLAY.INI.

```
EARSAFE  0 : 1
    ⬇️
EARSAFE  0 : 0
```

## Window is too small on high-resolution display, I want to larger more.

*:: Target v2.18.0+ ::*

You can increase window scale to 150% or 200% by editing SPCPLAY.INI.
```
SCALE    0 : 100
    ⬇️
SCALE    0 : 150
    or
SCALE    0 : 200
```

\* *If `SCALE` set to 150, text display may be slightly corrupted.*

## Text displayed in indicator is squashed, I want to change to another font.

*:: Target v2.18.0+ ::*

You can change a font by editing SPCPLAY.INI, please try specifying a name for an evenly spaced font.
```
FONTNAME 3 : 
    ⬇️
FONTNAME 3 : Lucida Console
```

## Menu bar does not displayed in English.

*:: Target v2.18.0+ ::*

Try editing SPCPLAY.INI to force it to display in English.
```
LANGUAGE 1 : 0
    ⬇️
LANGUAGE 1 : 2
```

## Sound is broken when loud echoes are used, returns to normal when sound is reduced.

*:: Target v2.18.0+ ::*

1. Try set to 🟥OFF in the "Settings" - "Expansion Flags" - "SNES Echo/FIR Method".
1. Try set to ✅ON in the "Settings" - "Expansion Flags" - "Disable FIR Filter".
1. Try set to ✅ON in the "Settings" - "Expansion Flags" - "Disable Echo".

The above steps may work around this problem, but outputted sound will be different from the actual device.  
If this problem does not occur on the actual device, or if the song is from a game that made by a game manufacturer, it may be a bug in SPCPLAY.  
I would appreciate it if you could report [issues](https://github.com/dgrfactory/spcplay/issues).

## My homebrew SPC is not playing properly.

*:: Target v2.18.0+ ::*

1. Try set the output to the same as the actual device.
   * See ["How to output as close as possible to the actual device"](https://github.com/dgrfactory/spcplay/wiki/How-to-use-SNES-SPC700-Player#how-to-output-as-close-as-possible-to-the-actual-device) section.
1. Try set to 🟥OFF in the "Settings" - "Expansion Flags" - "SNES Echo/FIR Method".
   * If solves problem, the same problem may occur when playing a song on the actual device.  
     Probably not enough memory capacity of the SPC700, not your PC.
   * Try reducing echo delay, changing echo address, or changing position of BRR data.

The above steps may work around this problem, but outputted sound will be different from the actual device.  
If this problem does not occur on the actual device, or if the song is from a game that made by a game manufacturer, it may be a bug in SPCPLAY.  
I would appreciate it if you could report [issues](https://github.com/dgrfactory/spcplay/issues).

### Why can other players play fine?

DSP of SNES is designed for 16-bits and 32kHz, and DSP data in processing is then stored in 64KB RAM.  
However, some emulators support larger bits and sampling rates for high-quality sound reproduction.  
To achieve this, sound buffer is allocated separately from 64KB APU RAM, where DSP data is stored.

SNESAPU similarly allocates memory for echo separate from the APU RAM.  
SNESAPU mimics behavior of DSP overwriting to APU RAM just like the actual device when "SNES Echo/FIR Method" option is turned ✅ON.  
However, the values ​​written to the APU RAM are not used for echo.  
By this behavior, results may differ from the actual device.

## Numeric fonts changed after updating to v2.19.2 or later, I want to change it back.

**[UPDATE]** *:: Target v2.21.0+ ::*

You can now select numeric font from the "Settings" - "Information Viewer" - "Numeric Font" menu.

|Font type|Sample image|
|---|---|
|Font like analog (presents by OffGao6502)|![analog font](https://dgrfactory.jp/img/spcplay-bmpfont-002.png)|
|Font like 7-segment display|![7-segment font](https://dgrfactory.jp/img/spcplay-bmpfont-001.png)|

## I want to prevent the leading blank time from being adjusted when some channels are output.

*:: Target v2.18.0+ ::*

When some channels are muted, leading blank time is not adjusted regardless of the setting.  
You can disable blank time adjustment all time by editing SPCPLAY.INI.
```
WAVBLANK 0 : 500
    ⬇️
WAVBLANK 0 : -1
```

## I scanned the package using VirusTotal, so some malwares were detected.

**[UPDATE]** *:: Target v2.21.0+ ::*

Malware may be detected in some vendors by VirusTotal, but this is likely a false-positive due to heuristic scanning.  
For minor software developer, false positives are giving a headache.

Now, I am aware of false positive detection cases from the following vendors:

* SecureAge (frequently, detected: `Malicious`)
* Bkav Pro (rarely, detected: `W32.AIDetectMalware`)
* Microsoft (rarely, detected: `Trojan:Win32/Wacatac.*!ml`)
* McAfee Scanner (rarely, detected: `Ti!************`)

Fortunately, some vendors has a false positive reporting page, so I plan to report on the stable version, but please note that I will not on the BETA version.  
It takes about a week from the time of requesting reanalysis of a false positive to receiving the results, so the stable release will be delayed by the same amount.

### Are there any other reliable alternatives?

If you are worried about using SPCPLAY, I recommend using other players what can use my improved SNESAPU.  
My recommendation is "Kuroneko SPC" (黒猫SPC) because it supported all SNESAPU proprietary extension options, and it supported for English display recently.  
Since the initial state is display in Japanese, please operate as follows to display in English:

1. Download [Kuroneko SPC](https://kurohane.net/seisanbutu.html), and extract the compressed file.
2. Download [Lang.ini from here](https://dgrfactory.jp/spcplay/Lang.ini) (Right click -> Save link as...), and save to same folder as "KuronekoSPC.exe".
3. Run KuronekoSPC.exe, and make sure the display is in English.

\* *Display in English is supported from version 220806 or later.*

The most reliable way is to build the binaries yourself from the source code.  
The build method is explained on the following page: [How to build](https://github.com/dgrfactory/spcplay/wiki/How-to-build)

## This player takes a little time to change the speed, seek, etc. while playing.

**[UPDATE]** *:: Target v2.21.2+ ::*

By default, the sound buffer is set to about 130ms.  
Therefore, SPCPLAY will take 130ms for any configuration changes to actually be applied.  
In addition until v2.21.1, the default was 500 ms.

This behavior is effective in preventing sound loss when the PC is overloaded, but may be inconvenient for some purposes.  
If you want faster response, change the sound buffer to a smaller size by editing SPCPLAY.INI.

```
BUFNUM   2 : 22
    ⬇️
BUFNUM   2 : 4
```

\* *If the number is too small, sound will be cut off. If you are concerned about sound skipping, increase this value gradually.*  
\* *Do not set this 3 or below. The system may become unstable.*

Modern computers are so powerful that prioritizing latency is not a problem in most cases.  
The following settings render at about 60Hz and provides balanced latency:  
(These values ​​became the default values ​​in v2.21.2)

```
BUFNUM   2 : 8
BUFTIME  2 : 17
```

## I want to create 8 .wav files easily, one for each channel.

**[UPDATE]** *:: Target v2.21.0+ ::*

To create multiple .wav files at once operation, try using the [[command-line option|How-to-use-SNES-SPC700-Player#create-a-wav-file]].  
For example, by creating a `.bat` file with the following content and running it, you can create `output-1 - 8.wav` from `input.spc` file.

```batch
start spcplay.exe
timeout 1
FOR %%I IN (1 2 3 4 5 6 7 8) DO start /wait spcplay.exe -wav -s %%I -o output-%%I.wav input.spc
```

\* *(v2.21.3+) The first 2 lines (start, timeout) can be omitted. If omitted, will run in CUI mode.*  
\*\* *The method using SPCCMD.EXE is **deprecated**, please update SPCPLAY.EXE to v2.21.0 or newer and use the command-line method of SPCPLAY instead.* \*\*

## I want to display in dark theme.

**[UPDATE]** *:: Target v2.20.3+ ::*

Try editing SPCPLAY.INI to change theme.
```
THEME    0 : 0
    ⬇️
THEME    0 : 1
```

![SNES SPC700 Player - Dark Theme](https://dgrfactory.jp/img/spcplay-004.png)

\* *Dark theme can be enabled on Windows 10/11 (22H2 or later). Other operating systems or versions may work, but are not confirmed to work.*  
\* *Uses some non-public APIs in Windows to achieve the dark theme. If SPCPLAY cannot start after changing, please revert THEME value.*

## What is the left number of the colon in each item in SPCPLAY.INI?

*:: Target v2.18.0+ ::*

```
THEME    0 : 0
        ⬆️
```

This number is the version for each item.  
If the fix makes the item's numeric value incompatible, this number will be incremented.  
If the version changes, the right value of the colon reverts to the default value.

## Seeking does not work properly.

**[UPDATE]** *:: Target v2.21.2+ ::*

Fast seeking is enabled by default.  
If used fast seeking skips DSP processing, so when the sound driver that reads the DSP state (register value), you will not be able to seek properly.  
This problem has been confirmed with Hudson's sound driver.

If you have problems with seeking, try set to 🟥OFF in the "Settings" - "Seek Time" - "Fast Seek".  
If you want to disable fast seek just for that moment, hold down the Ctrl key and press the seek bar, [REW], or [FF] button.  
As a side effect, keep in mind that seek processing is slow.