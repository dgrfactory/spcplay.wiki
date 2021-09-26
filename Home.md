# SNES SPC700 Player and improved SNESAPU.DLL

![SNES SPC700 Player](https://dgrfactory.jp/img/spcplaye.png)

## Overview

* The **SNES SPC700 Player** is a software for playing Super NES (SNES) music files (SPC) on your PC.
* Based on [SNESAPU.DLL](http://www.alpha-ii.com/) v2.0, which has a reputation for reproducibility and sound quality, it incorporates some of the features of the latest v3.0 and its own extensions.
* Simple and compact design.

## Features

* High quority, 32-bits floating-point mixing.
* Liner, cubic, gaussian, and sinc interporation.
* Change tone pitch (every semitone, -6 ~ +6), and play speed (1% ~ 800%).
* Mute, and force noise per channel.
* Same low-pass filter as in actual.
* BASS boost.
* Force disable DSP options. (surround, echo, pitch modulation, pitch bend, FIR, envelope, and noise)
* Graphic indicator, SPC700 and DSP registers viewer.
* Fast seek, A-B repeat.
* [[Script700|About-improved-SNESAPU.DLL#compatible-script700-support]] compatible engine.
* No need to install a another runtime or framework.
* Not save in system registry, so simply delete application's files to uninstall.

## Download binary

* Please visit [release page](https://github.com/dgrfactory/spcplay/releases).

## Supported OS

* x86 Windows 2000, XP, Vista, 7, 8, 8.1, 10
* x64 Windows Vista, 7, 8, 8.1, 10
* Maybe also work on Linux with [Wine](https://www.winehq.org/) installed, but not guaranteed to.

## Documents

* [[How to use SNES SPC700 Player]]
* [[About improved SNESAPU.DLL]]
* [[How to build]]
* [[FAQ]]