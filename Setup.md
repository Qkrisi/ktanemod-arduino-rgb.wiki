# Setup
***

*1.* Connect your LED / LED Strip to your Arduino (If you're using a LED Strip see [this image](https://hackster.imgix.net/uploads/attachments/954708/Screen-Shot-2019-08-17-at-10.12.28-PM-1024x569.png?auto=compress%2Cformat&w=1280&h=960&fit=max) (1k ohm resistors and TIP120 Darlington transistors) or see [this guide](https://create.arduino.cc/projecthub/najad/12v-rgb-led-with-arduino-fb6c46?f=1) to help you get started (Skip the `Code` part in the guide))

*2.* Connect your Arduino to your computer

*3.* In [Arduino IDE](https://www.arduino.cc/en/main/software) flash [this code](https://raw.githubusercontent.com/Qkrisi/ktanemod-arduino-rgb/master/ArduinoController/ArduinoController.ino) onto your Arduino

*4.* Download the #Arduino RGB Mod# from Steam Workshop and load it in KTaNE

*5.* Adjust the settings in the `Modsettings` folder (`arduinoRGB-settings.txt`) or use [Tweaks](https://steamcommunity.com/sharedfiles/filedetails/?id=1366808675)'s mod settings editor (You also need [Mod Selector](https://steamcommunity.com/sharedfiles/filedetails/?id=801400247) to use that) (Only edit the `baudRate` setting if you're familiar with the code you've flashed on your Arduino before! (And modified it of course))

*6.* Select the port on the holdable that has the Arduino attached to (On Linux if it doesn't succeed you either need to run the game as root or give read-write permissions to that port (`sudo chmod -R a+rwX "port name"`)

Enjoy! :smiley_cat: 
