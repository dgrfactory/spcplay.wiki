## Sound stops suddenly while playing music, but indicator appears to be working.

The **SNES SPC700 Player** will stop playback to protect your ears and equipment in the event of unexpectedly loud volume.  
If you want to disable this behavior, lower volume in settings, or edit SPCPLAY.INI.

*v2.19.5 or later:*
```
EARSAFE  0 : 1
    ⬇️
EARSAFE  0 : 0
```

*v2.19.4 or earlier:*
```
OPTION   0 : 4353
    ⬇️
OPTION   0 : 2147488001
(Add 2147483648 to original value)
```

## Window is too small on high-resolution display, I want to larger more.

You can increase window scale to 150% or 200% by editing SPCPLAY.INI.
```
SCALE    0 : 100
    ⬇️
SCALE    0 : 150
    or
SCALE    0 : 200
```

\* *If `SCALE` set to 150, the display may be slightly corrupted.*

## Text displayed in indicator is corrupt, I want to change to another font.

You can change a font by editing SPCPLAY.INI, please try specifying a name for an evenly spaced font.
```
FONTNAME 3 : 
    ⬇️
FONTNAME 3 : Lucida Console
```

## Menu bar does not displayed in English.

Try editing SPCPLAY.INI to force it to display in English.
```
LANGUAGE 1 : 0
    ⬇️
LANGUAGE 1 : 2
```

## Sound is broken when loud echoes are used, returns to normal when sound is reduced.

1. Try set to 🟥OFF in the "Settings" - "Expansion Flags" - "SNES Echo/FIR Method".
1. Try set to ✅ON in the "Settings" - "Expansion Flags" - "Disable FIR Filter".
1. Try set to ✅ON in the "Settings" - "Expansion Flags" - "Disable Echo".

If this problem does not occur on the actual device, or if the song is from a game that has already been released, it may be a bug in this software.  
I would appreciate it if you could report [issues](https://github.com/dgrfactory/spcplay/issues).

## My homebrew SPC is not playing properly.

1. Try set to 🟥OFF in the "Settings" - "Expansion Flags" - "SNES Echo/FIR Method".
   * If solves problem, the same problem may occur when playing a song on the actual device.  
     Probably not enough memory capacity of the SPC700, not your PC.
   * Try reducing echo delay, changing echo address, or changing position of BRR data.
1. Try all set to 🟥OFF in the "Settings" - "Expansion Flags".

If this problem does not occur on the actual device, or if the song is from a game that has already been released, it may be a bug in this software.  
I would appreciate it if you could report [issues](https://github.com/dgrfactory/spcplay/issues).

If you want to test under conditions as close as possible to the actual device, please see ["How to output as close as possible to the actual device"](https://github.com/dgrfactory/spcplay/wiki/How-to-use-SNES-SPC700-Player#how-to-output-as-close-as-possible-to-the-actual-device) section.

### Why can other players play fine?

DSP of SNES is designed for 16-bit and 32kHz, and DSP data in processing is then stored in 64KB RAM.  
However, some emulators support larger bits and sampling rates for high-quality sound reproduction.  
To achieve this, sound buffer is allocated separately from 64KB APU RAM, where DSP data is stored.

SNESAPU similarly allocates memory for echo separate from the APU RAM.  
SNESAPU mimics behavior of DSP overwriting to APU RAM just like the actual device when "SNES Echo/FIR Method" option is turned ✅ON.  
However, the values ​​written to the APU RAM are not used for echo, so the sound quality does not deteriorate.

## Numeric fonts changed after updating to v2.19.2 or later, I want to change it back.

**[UPDATE]** *Since v2.21.0:*  
You can now select numeric font from the "Settings" - "Information Viewer" - "Numeric Font" menu.

---

Try editing SPCPLAY.INI to revert to the previous font.
```
BMPFONT  0 : 0
    ⬇️
BMPFONT  0 : 1
```

|Value|Font type|
|---|---|
|`0`|Font like analog (presents by OffGao6502)<br>![analog font](https://dgrfactory.jp/img/spcplay-bmpfont-002.png)|
|`1`|Font like 7-segment display<br>![7-segment font](https://dgrfactory.jp/img/spcplay-bmpfont-001.png)|

## I want to prevent the leading blank time from being adjusted when some channels are output.

**[UPDATE]** *Since v2.19.4:*  
When some channels are muted, leading blank time is not adjusted regardless of the setting.

---

Leading blank time adjustment can be disabled by editing SPCPLAY.INI.
```
WAVBLANK 0 : 500
    ⬇️
WAVBLANK 0 : -1
```

## I scanned the package using VirusTotal, so some malwares were detected.

Malware may be detected in some vendors by VirusTotal, but this is likely a false-positive due to heuristic scanning.  
For minor software developer, false positives from virus scans are giving a headache.

**[UPDATE]** *Since v2.21.0:*  
False positives are now almost not reported except SecureAge and Yomi Hunter (and rarely Bkav Pro).  
Fortunately, SecureAge has a false positive reporting page, so I plan to report on the stable version, but please note that I will not on the BETA version.

**[UPDATE]** *Since v2.20.1:*  
The compiler for building SPCPLAY.EXE has been changed from Boland Delphi to [Free Pascal](https://www.freepascal.org/).  
As a result, expect to reduce the number of false positives by VirusTotal, but the number of detections will not be completely zero.

### Are there any other reliable alternatives?

If you are worried about using SPCPLAY, I recommend using other players what can use my improved SNESAPU.DLL.

* Kuroneko SPC - https://kurohane.net/seisanbutu.html
* KbMedia Player - https://kobarin.sakura.ne.jp/
* Music Player - https://debu0510.ifdef.jp/softr/souko.html
* hoot - http://dmpsoft.s17.xrea.com/

My recommendation is "Kuroneko SPC".  
It supports all SNESAPU proprietary extension options, and has been adapted to English recently (without of a few).  
Since the initial state is display in Japanese, please operate as follows to display in English:

1. Download ["Kuroneko SPC"](https://kurohane.net/seisanbutu.html) (黒猫SPC), and extract the compressed file.
2. Download [Lang.ini from here](https://dgrfactory.jp/spcplay/Lang.ini) (Right click -> Save link as...), and save to same folder as "KuronekoSPC.exe".
3. Run KuronekoSPC.exe, and make sure the display is in English.

\* *Display in English is supported from version 220806 or later.*

## This player takes a little time to change the speed, seek, etc. while playing.

By default, the sound buffer is set to about 500ms.  
Therefore, it takes 500ms from the time some change is made to the time it is actually applied.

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

```
BUFNUM   2 : 8
BUFTIME  2 : 17
```

## I want to create 8 .wav files easily, one for each channel.

**[UPDATE]** *Since v2.21.0:*  

To create multiple .wav files at once operation, try using the [[command-line option|How-to-use-SNES-SPC700-Player#create-a-wav-file]].  
For example, by creating a `.bat` file with the following content and running it, you can create `output-1 ~ 8.wav` from `input.spc` file.

```batch
start spcplay.exe
timeout 1
FOR %%I IN (1 2 3 4 5 6 7 8) DO start /wait spcplay.exe -wav -s %%I -o output-%%I.wav input.spc
```

---

\*\* *The method below is **deprecated**, please update SPCPLAY.EXE to v2.21.0 or newer and use the command-line method of SPCPLAY instead.* \*\*

Try use SPCCMD.EXE (CUI tool). SPCCMD is included in the [v2.20.0 package](https://github.com/dgrfactory/spcplay/releases/tag/2.20.0.8227).  
For example, by creating a `.bat` file with the following content and running it, you can create `output-1 ~ 8.wav` from `input.spc` file.

```batch
FOR /f "DELIMS=" %%A IN ('spccmd -gm --ch') DO SET MUTE=%%A
FOR %%I IN (1 2 3 4 5 6 7 8) DO (
  spccmd -sm %%I --rev --quiet
  spccmd -cw input.spc output-%%I.wav
)
spccmd -sm %MUTE% --quiet
```

## I want to display in dark theme.

*Since v2.20.3:*  
Try editing SPCPLAY.INI to change theme.
```
THEME    0 : 0
    ⬇️
THEME    0 : 1
```

![SNES SPC700 Player - Dark Theme](https://dgrfactory.jp/img/spcplay-004.png)

\* *Dark theme can be enabled on Windows 10/11 (22H2 or later). Other operating systems or versions may work, but are not confirmed to work.*  
\* *Uses some non-public APIs in Windows to achieve the dark theme. If SNES SPC700 Player cannot start after changing, please restore the settings.*

## What is the left number of the colon in each item in SPCPLAY.INI?

```
        ⬇️
THEME    0 : 0
```

This number is the version for each item.  
If the fix makes the item's numeric value incompatible, this number will be incremented.  
If the version changes, the right value of the colon reverts to the default value.