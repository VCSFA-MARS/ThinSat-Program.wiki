# Lab 6: Using the FlashTool

To perform this lab you will need:

1. IP01 xChip- USB module
2. CW01 xChip- WiFi module and processor
3. SL01 xChip- Visible light and UVA/UVB sensor
4. SW01 xChip- Humidity, Pressure, and Temperature Sensor
5. 3 Connector pieces

***

The FlashTool is developed by XinaBox Inc. Please review their website for full support. LINK

## Assembly

Click your pieces together using the connector pieces.

![Lab 6 Setup](tutorial-images/lab-6-setup.jpg)

## Install the XinaBox FlashTool
> Currently the FlashTool only works on Windows Machines

1. Download [xinaboxFlashTool.exe](https://github.com/xinabox/FlashTool/releases/latest).
2. Install the program and any drivers required.

## Flash
Flashing is a way to upload premade software and instructions directly to the 'brain' of your xChips. The FlashTool sets up a

![FlashTool Screencap](tutorial-images/flashtool-cap.jpg)

1. Open the FlashTool program.
2. Plug your xSystem in to any USB port.
3. Select the port that your xSystem is connected to.
4. Click `Flash` and wait for the green status bar 


## Connect to the Internet







Click Flash

Wait for the green bar to complete

Unplug ☒IP01 and ☒CW01

Configuration Steps:

Video 4m12s-8m33s

These steps can also be used to reconfigure the ☒CW01 to - for example - new coordinates or new WiFi

Insert into USB power source
Within 3 minutes, connect to the ☒CW01, connect a device to WiFi AP: XINABOX_<number>. Password is password
On some devices a captive portal will show up, but if doesn’t, simply browse to http://192.168.4.1
Follow the configuration screens and for better usage, complete all fields as accurate as possible
Note: You must fill in DeviceName and Index, otherwise you will not see any data

Dashboard Steps:

Video 8m33s-

Watch the video at least the first 1-2 min
Notes:
LEDs:

Solid 🔵 means hotspot active, waiting for your connection to XINABOX_<number>. Timeout after 3 min.
Solid 🍏 means that the WiFi is connected
Flashing 🔴 means lost WiFi connectivity
Flashing 🔵 means conectivity to our MQTT server is lost
USB Driver

If you have issues with USB drivers for the ☒IP01, then go here ☒IP01, and install the driver from the drivers folder.

WiFi Connection

Since the ☒CW01 doesn't have a keyboard and a screen, and still needs to be configured, the ☒CW01 will initiate an access point or hotspot allowing you to configure the unit.
Certain devices doesn't like to connect to a hotspot without a password, so we have given a simple password. Since the ☒CW01 doesn't connect to the internet during this process, there are no security risk in this phase.
The ☒CW01 only supports WPA/WPA2 Personal, which means just a Password. We are working on WPA/WPA2 Enterprise, where both Username and Password is used.
While every effort has been made to avoid security issues, such as disabling Over The Air update (for now), no warranty can be given.
