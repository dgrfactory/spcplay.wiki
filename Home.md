# SNES SPC700 Player and improved SNESAPU.DLL

Classic Theme on Windows 10  
![SNES SPC700 Player - Classic Theme](https://dgrfactory.jp/img/spcplay-002.png)  
[[Dark Theme|FAQ#i-want-to-display-in-dark-theme]] on Windows 11 *(v2.20.3+)*  
![SNES SPC700 Player - Dark Theme](https://dgrfactory.jp/img/spcplay-004.png)

## Overview

* The **"SNES SPC700 Player"** is a Windows application for playing Super NES (SNES) music files (SPC) on your PC.
* It is based on [[SNESAPU.DLL|About improved SNESAPU.DLL]] v2.0, which has a reputation for high sound quality, and includes some features of v3.0, proprietary enhancements, and numerous bug fixes.
* This player has a very simple design, but offers a number of features specific to SPC playback. See the ["Features"](#features) section for details.

## Features

* High quality sound: 32-bits floating-point mixing, max 96kHz, and crackle-noise canceller.
* [[Simple graphic indicator|How-to-use-SNES-SPC700-Player#graphic-indicator]], SPC700/DSP register values and ID666 viewer.
* [[Script700|About-improved-SNESAPU.DLL#compatible-script700-support]] compatible engine.
* Mute each channel (instrumental part).
* Change tone pitch (every semitone, -6 ~ +6), play speed (1% ~ 800%), and volume (5% ~ 400%).
* Fast seeking using a caching mechanism (rewinding is especially fast).
* 2-points Linear, 4-points Cubic, 4-points Gaussian, and 8-points Sinc interporation.
* Low-pass filter with the same cutoff frequency as the actual device.
* Some additional DSP functions (BASS boost, reverse L/R, and synchronize envelope speed).
* Force disable DSP options (surround, main/echo, FIR, pitch modulation/bend/limit, envelope, and noise).
* Supported ID666 playback/fade-out settings, [[endless playback|How-to-use-SNES-SPC700-Player#how-to-endless-playback]] is also possible.
* Songs transition seamlessly by silent detection if not set playback time in ID666.
* Various repeat methods (single, loop all, random, shuffle, A-B repeat).
* Slightly unreliable BPM analyzer (range 60 ~ 200).
* [[Kankichi-kun driver's tuning parameter (base pitch) searcher|https://github.com/dgrfactory/spcplay/issues/42]].
* [[SPC to WAV|How-to-use-SNES-SPC700-Player#how-to-save-music-as-a-wav-file]] in GUI/CUI.
* Simple debugger in CUI: [[SPC700 break point|How-to-use-SNES-SPC700-Player#breakpoint-in-spc700-processing]], [[DSP cheat|How-to-use-SNES-SPC700-Player#cheat-dsp-registers]], [[write to SPC700 ports|How-to-use-SNES-SPC700-Player#write-to-spc700-ports]].
* No need to install another runtime and framework packages, works standalone.
* Not save data in system registry, so simply delete application's files to uninstall.
* Simple and compact design condensed into one window.

## Download binary

* [Latest stable version](https://github.com/dgrfactory/spcplay/releases/latest)
* [All releases (with BETA)](https://github.com/dgrfactory/spcplay/releases)

## Supported OS

Latest stable version:
* i386/x86: Windows XP SP2+, Vista, 7, 8, 8.1, 10
* amd64/x86_64: Windows Vista, 7, 8, 8.1, 10, 11

Notes:
* *SPCPLAY runs via WOW64 on amd64/x86_64 systems, and there are no plans to release an x64 version. However, an x64 version of SNESAPU is already available.*  
* *It has not been tested in arm64/aarch64 environments equipped with ARM-based CPUs.*  
* *It may also work on macOS/Linux with [Wine](https://www.winehq.org/) installed, but operation is NOT guaranteed. Use at your own risk.*

## Design Philosophy

SPCPLAY (a front-end for SNESAPU) is designed with the following core principles in mind:

1. Balancing High Functionality and Simplicity:  
   SPCPLAY focuses on fully utilizing the native capabilities and expressive power of the SNESAPU playback engine.  
   At the same time, features unrelated to playing and listening to SPC files are intentionally omitted to ensure fast startup, low memory usage, and straightforward operation.

2. High Compatibility and Lightweight Performance via Standard APIs:  
   SPCPLAY uses only the standard Windows `waveOut` API for audio output and basic Win32 APIs for the user interface.  
   As a result, it requires no additional runtime or framework installations, running lightweight and standalone across a wide range of Windows environments.

3. Unified Single-Window Interface:  
   SPCPLAY intentionally avoids multiple windows and does not support full-screen mode.  
   Free from the excessive whitespace common in modern UIs, it maintains a compact, classic design that takes up minimal screen space even when kept open continuously.

## Documents

* [[How to use SNES SPC700 Player]]
* [[About improved SNESAPU.DLL]]
* [[How to build]]
* [[FAQ]]

## Partners

* [KUROHANE Works](https://kurohane.net)
* [G.I.M.I.C Project](https://gimic.jp)

## 3rd-party tools

* [SNES SPC700 Player Memory Viewer](https://github.com/gocha/spcmem)