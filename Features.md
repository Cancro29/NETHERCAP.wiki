# Features

## Deauth
Availibility : ESP8266, ESP32, BW16 <br>
Send a deauthentication packet that prevents clients from connecting to single or more target.<br>

## Deauth All
Availibility : ESP8266, ESP32 <br>
Send a deauthentication packet that prevents clients from connecting to all scanned target. The targets will be refreshed every 1 minutes.<br>

## Precise Deauth
Availibility : ESP8266 <br>
Send a spacialized deauthentication packet that prevents clients from connecting to all scanned target. Use this if the target has immunity to regular deauth attack. This feature disables SoftAP so you cannot combine it with Evil-Twin<br>

## True Deauth
Availibility : ESP8266, ESP32 <br>
Send deauthentication packet to ALL visible target. This feature has same effect as Deauth All but in real-time. Wi-Fi devices that just got turned on will instantly affected. This feature disables SoftAP so you cannot combine it with Evil-Twin<br>

## Evil-Twin
Availibility : ESP8266 <br>
Create a cloned Access Point that mimics target's BSSID. This AP has a Captive Portal that asks for password. After the password obtained, the password will be verified with original Access Point.<br>

## Rogue AP
Availibility : ESP8266, ESP32 <br>
Create an Access Point that mimics public free wifi. This AP has a Captive Portal that asks for user credentials. After the credentials obtained, it will be stored in log. The credentials that gets asked depends on what custom HTML is assigned. <br>

## Extender
Availibility : ESP8266, ESP32 <br>
Make ESP8266 or ESP32 act like a Wi-Fi repeater.<br>

## Station Counter
Availibility : ESP8266 <br>
See how many users are connected to the target. The result is stored on Log page<br>

## Station Observer
Availibility : ESP8266 <br>
Same as Station Counter but it scanss on all target<br>

## Custom HTML
Availibility : ESP8266 <br>
Assign a custom HTML to your liking.<br>

## File Manager
Availibility : ESP8266, ESP32 <br>
Upload, rename, delete, view, flash your files in one menu<br>

## Monitor Page
Availibility : ESP8266, ESP32 <br>
Monitors the status of your ESP8266 or ESP32<br>

## Event Logger
Availibility : ESP8266, ESP32 <br>
View the important events that happened and stored on Log page<br>

## Local Remote
Availibility : ESP8266 <br>
Control another NETHERCAP device. <br>

## Deauth Detector
Availibility : ESP8266, ESP32 <br>
Detect deauthentication attacks in real-time. This feature requires OLED display. <br>

## OTA Update
Availibility : ESP8266 <br>
Flash binary file without connecting to USB. <br>

## Custom AP
Availibility : ESP8266, ESP32 <br>
Set your custom AP and Password to make it less obvious.<br>

## OLED Display
Availibility : ESP8266, ESP32 <br>
Display informations on OLED display<br>
