<div align="center">

![miyoo-cfw](https://user-images.githubusercontent.com/16083854/146627334-6ecc3d84-b569-4365-b01d-efdae21f79d7.png)

> The custom firmware allows you to play a wide variety of consoles/computers thanks to numerous emulators available to it as well some ports of games. The next guide was made to help anyone to setup it to the console.

---

![miyoo-consoles](https://user-images.githubusercontent.com/16083854/221029395-26b04557-dccf-40bd-a059-b9928553ee4f.png)

</div>

## Compatible Consoles
- BittBoy v1, v2, v2.5, v3, v3.5
- Pocket Go
- PowKiddy Q90
- PowKiddy V90
- PowKiddy Q20 Mini
- Sup M3 v1, v2 <sup>(See notes)</sup>
- XYC Q8
- RS-77 <sup>(Not confirmed)</sup>
- Powkiddy X7 <sup>(Not confirmed)</sup>

**Notes:**  Only devices with Allwinner ``F1C100S`` or ``F1C500S`` SOC are supported and even these can come with not fully compatible components (e.g. unfamiliar LCD display). There were reports of console revisions with "updated" SOC - ``F1E200``.

The **Not confirmed** consoles are not supported yet, these consoles are under revision and may not be on the final compatibility list.

# General Information

### SD Card
Is <b>highly</b> recommended to <b><u>NOT</u></b> use the SD card included in the package with the console or unbranded ones, it can be corrupted easily without reason due its bad quality. We recommend to use the common brands, 2GB minimum and class 10 for faster install process.

---

### Brightness workaround
If the console hotkeys for brightness doesn't work for some reason, you can try to edit _(with a text editor)_ and increase the number in the `.backlight.conf` file placed on the **main** partition of your SD card.

---

### Shutting down the console
- Not shutting down safely can cause micro SD corruption
- To safely shut down the console:
  - Exit from the emulator or game you are playing to return to the main menu (gmenu)
  - Hold the Start button to open the Power Menu
  - Press A to shut down
  - Alternatively you can go to the settings section and use the "Shutdown" icon or use the *Quick Shutdown Hotkey*
  - When the screen turns black, flick the power switch

---
 
### Screen timeout/sleep mode
This only applies while in the main menu:
- Pressing the R/Reset button will put the device into sleep/suspend mode
  - Press R/Reset again to wake it up
- The default screen timeout is 90 seconds, after this the screen will go black (the device will go to sleep)
- The default power timeout is 10 minutes, after the console has been idle for 10 minutes it will perform a soft shutdown
  - Once this has occurred, you must flick the power switch off and back on to wake the device

---

### Alternative to access the "main" partition on Windows 7 or 8
<a href="https://user-images.githubusercontent.com/16083854/61264146-7d710e80-a759-11e9-99e4-de446c032818.jpg"><img src="https://user-images.githubusercontent.com/16083854/61264146-7d710e80-a759-11e9-99e4-de446c032818.jpg"></a>