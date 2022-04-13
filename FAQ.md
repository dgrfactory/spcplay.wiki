## Sound stops suddenly while playing music, but indicator appears to be working.

* The **SNES SPC700 Player** stops playing to protect your ears and equipment in the event of an unexpected loud volume.
* If you want to disable this behavior, lower the volume in the settings, or edit the SPCPLAY.INI.
  ```
  OPTION   0 : 4353
      ⬇️
  OPTION   0 : 2147488001
  (Add 2147483648 to the original value)
  ```

## Window is too small on high-resolution display, want to larger more.

* You can increase the window scale by 1.5 or 2 times by editing the SPCPLAY.INI.
  ```
  SCALE    0 : 100
      ⬇️
  SCALE    0 : 150
      or
  SCALE    0 : 200
  ```

## Text displayed in indicator is corrupt, want to change to another font.

* You can change the font by editing the SPCPLAY.INI, please try specifying a name for the evenly spaced font.
  ```
  FONTNAME 3 : 
      ⬇️
  FONTNAME 3 : Lucida Console
  ```

## Menu bar does not displayed in English.

* Try editing the SPCPLAY.INI to force it to display in English.
  ```
  LANGUAGE 1 : 0
      ⬇️
  LANGUAGE 1 : 2
  ```

## Sound is broken when loud echoes are used, returns to normal when sound is reduced.

If you are using v2.19.0 or later:

* First, try setting the following flags to OFF.  
  "Settings" -> "Expansion Flags" -> "SNES Echo/FIR Method"
* If turning OFF this flag solves problem, the same problem may occur when playing a song on the actual device.
* If problem does not occur on the actual device, it may be a bug in this software.  
  I would appreciate it if you could report [issues](https://github.com/dgrfactory/spcplay/issues).

## My homebrew SPC is not playing properly.

If you are using v2.19.0 or later:

* First, try setting the following flags to OFF.  
  "Settings" -> "Expansion Flags" -> "SNES Echo/FIR Method"
* If turning OFF this flag solves problem, the same problem may occur when playing a song on the actual device.  
  Probably not enough memory capacity of the SPC700, not your PC.
* Try reducing the sequence data or echo delay by experimenting.