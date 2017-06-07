# Setting up Arduino IDE for x-chips

x-chips run on an Arduino variant called ESP2866. Catchy, right? This chip is not supported "out of the box" by the Arduino IDE. Fortunately, it's easy to get up and running.

## Installing the ESP2866 Drivers

### Step 1:

Open the Arduino IDE. On Windows computers click on `File > Preferences` or `Arduino > Preferences` for Mac users.

This will bring up the preferences pane:

![](xinabox-images/arduino-preferences.png)

Now click on the "Additional Board Manager URLs" item, which will bring up a smal editing window. Add the following URL to the list. 

```http://arduino.esp8266.com/stable/package_esp8266com_index.json ```

If you just started with Arduino, this list will be empty. Long time users may have other URLs in the list. Don't worry, just add this one to the end of the list.

Your window should look something like this:

![](xinabox-images/arduino-preferences-board-manager.png)


Click OK to add the URL and click OK to accept the changes to your Arduino IDE's preferences.

### Step 2

Now that the Arduino IDE knows where to look for the drivers, it's time to add them.

Click on ```Tools > Board: "Arduino/Genuino Uno```

Your system might have different text in the quotation marks, depending on what Arduino you were using last.

![](xinabox-images/arduino-tools-board.png)

This will open a list of all the Arduino processors your IDE currently supports. If you see ESP2866, click it and you're done!

![](xinabox-images/arduino-board-manager.png)

For new users (or users who want to update their drivers), select the "Boards Manager..." from the top of the list. This will bring up the following menu.

![](xinabox-images/arduino-board-manager-installing.png)


You can scroll through to find ```esp8266``` or you can type into the search bar at the top to narrow it down. Once you find the ```esp8266 by ESP8266 Community``` item, select Install.

That's it, you're done. Now we're ready talk to the x-chips, right?

Wrong! We're so close, but there's one more thing we need to do.

### Step 3


If you are a using Windows 7 or earlier, you will likely need FTDI drivers. These drivers allow the USB control chip in the x-chip USB interface to talk to your computer. 

Download the latest [FTDI drivers](https://github.com/xinabox/xIP01/blob/master/drivers/FTDI%20Driver%20(CDM_v2.12.00_WHQL_Certified).exe) and install them. Windows 7 users may need to "Run as Administrator"

Once installation is complete, your computer should recognize the x-chips when you connect by USB.

That's it! Now it's time to install the x-inabox libraries in [part 2](Installing-xchip-libraries).
