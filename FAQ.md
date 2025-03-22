# FAQ

### Q : I am not sure which version to install on my ESP8266 <br>
### A : The naming standard for NETHERCAP goes like this : <br>

FIRMWARE VERSION_OLED DRIVER_OLED_SIZE_BOARD TYPE OR SPI SIZE <br>
If the firmware have name like this: <br>
NETHERCAPV2.7_SSD1306_0.66INCH_WemosD1MiniPro.bin <br>

That means the binary file is NETHERCAP Version 2.7 for OLED using SSD1306 driver with size of 0.66 inch, This is for WemosD1MiniPro which have 16 MB of SPI Flash size <br>

### Q : Can I install NETHERCAP in my ESP8266 without buttons and OLED? <br>
### A : Yes you can, NETHERCAP is designed to work with minimum hardware. Buttons and OLED are optional but can be added for easier operation <br><br>

### Q : But i am still not sure which file i need to flash <br>
### A : Just choose the file with "NodeMCU" on it's file name <br><br>

### Q : I bought prebuild module, can I update it? <br>
### A : Yes you can <br><br>

### Q : How to update? <br>
### A : The update process is similar to flashing. Read https://github.com/Cancro29/NETHERCAP/wiki/Preparation and https://github.com/Cancro29/NETHERCAP/wiki/Installation to perform installation<br><br>

### Q : I am afraid this update will broke my ESP8266? <br>
### A : You can choose not to update it. Otherwise, you can take the risk and try the update <br><br>

### Q : My ESP8266 is not working properly after the update, how to fix this? <br>
### A : Wipe and reflash your ESP8266. See https://github.com/Cancro29/NETHERCAP/wiki/Installation#method-2--nethercap-web-flasher <br><br>

### Q : What does "TRIAL" mean? <br>
### A : That means the usage is limited by time for up to 10 minutes <br><br>

### Q : How to get the unrestricted version? <br>
### A : Contact me on Telegram and do payment <br><br>

### Q : Can I flash the full version on another ESP8266? <br>
### A : The full version is for 1 ESP8266. You cannot duplicate it <br><br>

### Q : How does the full version gets delivered? <br>
### A : After payment, wait for 1x24 hours or less. I will send the binary file on Telegram chat <br><br>

### Q : I tried to deauth a target, but it does not work <br>
### A : There are several factors : <br>
1. The target is a Dual-Band router. ESP8266 only supports 2.4 Ghz, deauthing will only make the target switch to 5 Ghz<br>
Solution : use NETHERCAP for BW16 <br>
2. The target has some sort of deauth immunity <br>
Solution : Try using Precise Deauth. <br><br>
