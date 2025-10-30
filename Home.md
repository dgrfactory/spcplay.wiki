# SNES SPC700 Player and improved SNESAPU.DLL

Classic Theme on Windows 10  
![SNES SPC700 Player - Classic Theme](https://dgrfactory.jp/img/spcplay-002.png)  
[[Dark Theme|FAQ#i-want-to-display-in-dark-theme]] on Windows 11 *(v2.20.3+)*  
![SNES SPC700 Player - Dark Theme](https://dgrfactory.jp/img/spcplay-004.png)

## Overview

* The **"SNES SPC700 Player"** is a Windows application for playing Super NES (SNES) music files (SPC) on your PC.
* Based on [[SNESAPU.DLL|About improved SNESAPU.DLL]] v2.0 which has a reputation for sound quality, includes some features of v3.0 and proprietary enhancements, and fixes many bugs.
* This player is very simple design, but has a number of features specific to playing SPC, see ["Features"](#features) section for details.

## Features

* High quality sound: 32-bits floating-point mixing, max 96kHz, and crackle-noise canceller.
* 2-points Linear, 4-points Cubic, 4-points Gaussian, and 8-points Sinc interporation.
* Change tone pitch (every semitone, -6 ~ +6), and play speed (1% ~ 800%).
* Mute, and force noise each channel (instrumental part).
* Low-pass filter with the same cutoff frequency as the actual device.
* Some additional DSP functions (BASS boost, reverse L/R, and synchronize envelope speed).
* Force disable DSP options (surround, main/echo, FIR, pitch modulation/bend/limit, envelope, and noise).
* Simple graphic indicator, and SPC700 and DSP registers viewer.
* Fast seek (especially rewind).
* Various repeat methods (single, loop all, random, shuffle, A-B repeat).
* Slightly unreliable BPM analyzer (range 60 ~ 200).
* [[Script700|About-improved-SNESAPU.DLL#compatible-script700-support]] compatible engine.
* No need to install another runtime and framework packages, works standalone.
* Not save data in system registry, so simply delete application's files to uninstall.
* Simple and compact design condensed into one window.

## Download binary

* [Latest stable version](https://github.com/dgrfactory/spcplay/releases/latest)
* [All releases (with BETA)](https://github.com/dgrfactory/spcplay/releases)

## Supported OS

*Latest stable version:*
* x86 Windows XP SP2+, Vista, 7, 8, 8.1, 10
* x64 Windows Vista, 7, 8, 8.1, 10, 11

\* *In x64, runs on WOW64. No plans to release an x64 native currently.*  
\* *Maybe also work on macOS/Linux with [Wine](https://www.winehq.org/) installed, but NOT guaranteed to, use at your own risk.*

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