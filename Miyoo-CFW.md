<div align="center">

![miyoo-consoles](https://user-images.githubusercontent.com/16083854/221029395-26b04557-dccf-40bd-a059-b9928553ee4f.png)

</div>
<table align="center"><tr><th>
Miyoo Custom Firmware
</th></tr></table>

> The custom firmware allows you to play a wide variety of consoles/computers thanks to numerous emulators available to it as well some ports of games. The next guide was made to help anyone to setup it to the console.

<div align="center">
<strong>Notes:</strong><br>
The next list is about some useful things to use this consoles<br>
For <strong>custom firmware</strong> setup go to the sidebar menu or click <a href="https://github.com/TriForceX/MiyooCFW/wiki/Custom-Firmware-Setup">here</a><br><br></div>

<table align="center"><tr><th>
Is <b>highly</b> recommended to <b><u>NOT</u></b> use the SD card included in the package with the console, it can be corrupted easily without reason due its bad quality.
</th></tr></table>

---

### Console Hotkeys
For MiyooCFW 2.0.0 release and above:

Option | Bittboy | PocketGo | PowKiddy Q90 & Q20 | PowKiddy V90 | XYC Q8 | SUP M3
:-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----:
Brightness Up | R + &rarr; | Reset + &rarr; | Rfunction + &rarr; | Reset + &rarr; | VOL + &rarr; | HOME + &rarr;
Brightness Down | R + &larr; | Reset + &larr; | Rfunction + &larr; | Reset + &larr; | VOL + &larr; | HOME + &larr;
Volume Up | R + &uarr; | Reset + &uarr; | Rfunction + &uarr; | Reset + &uarr; | VOL + &uarr; | HOME + &uarr;
Volume Down | R + &darr; | Reset + &darr; | Rfunction + &darr; | Reset + &darr; | VOL + &darr; | HOME + &darr;
Screenshot | R + Start | Reset + Start | Rfunction + Start | Reset + Start | VOL + A | HOME + Start
Force-close app | R + Select | Reset + Select | Rfunction + Select | Reset + Select | VOL + B | HOME + Select
Soft-close app |  |  |  | Reset + L2
Quick Shutdown |  |  |  | Reset + R2
Simulated L1 | R + B |
Simulated R1 | R + A |
Simulated L2 | R + TB | Reset + L1 | Rfunction + L1 |  | VOL + L1 | HOME + L1
Simulated R2 | R + TA | Reset + R1 | Rfunction + R1 |  | VOL + R1 | HOME + R1
Simulated L3 | | Reset + Y | | Reset + L1 | VOL + Y | HOME + Y
Simulated R3 | | Reset + X | Rfunction + Lfunction | Reset + R1 | VOL + X  | HOME + X

**NOTES:**  
- Lfunction is an extra left button on Q20 and "-" button on Q90 (acts as L3 key)
- Rfunction is an extra right button on Q20 and "+" button on Q90 (acts as RESET/MENU key)
- for 1.3.3 legacy image, the above Bittboy hotkeys layout is applied through out all consoles, with two exceptions: 
	- RESET+SELECT acts as "Quick Shutdown"
	- Simulated L2/R2 hotkeys mimic in fact L3/R3
	

### Brightness workaround
If the console hotkeys for brightness doesn't work for some reason, you can try to edit _(with a text editor)_ and increase the number in the `.backlight.conf` file placed on the **main** partition of your SD card.

### Shutting down the console
- Not shutting down safely can cause micro SD corruption
- To safely shut down the console:
  - Exit from the emulator or game you are playing to return to the main menu (gmenu)
  - Hold the Start button to open the Power Menu
  - Press A to shut down
  - Alternatively you can go to the settings section and use the "Shutdown" icon or use the *Quick Shutdown Hotkey*
  - When the screen turns black, flick the power switch
 
### Screen timeout/sleep mode
This only applies while in the main menu:
- Pressing the R/Reset button will put the device into sleep/suspend mode
  - Press R/Reset again to wake it up
- The default screen timeout is 90 seconds, after this the screen will go black (the device will go to sleep)
- The default power timeout is 10 minutes, after the console has been idle for 10 minutes it will perform a soft shutdown
  - Once this has occurred, you must flick the power switch off and back on to wake the device

### Alternative to access the "main" partition on Windows 7 or 8
<a href="https://user-images.githubusercontent.com/16083854/61264146-7d710e80-a759-11e9-99e4-de446c032818.jpg"><img src="https://user-images.githubusercontent.com/16083854/61264146-7d710e80-a759-11e9-99e4-de446c032818.jpg"></a>