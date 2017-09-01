# Installing Arduino IDE

The Arduino IDE is an open-source software for programming various electronic devices. IDE stands for "Integrated Development Environment", which means you can  write, test and upload your code all from the same place.

1. Download and install from [Arduino.cc](https://www.arduino.cc/en/Main/Software). Use the "Windows Installer" version.
2. Follow the installer prompts. It may ask you for permission to install some drivers. Select 'Yes'.
3. Launch Arduino after install.

  You will see a programming window with an empty program template. This is the basic required structure of the Arduino language.

  ![Arduino IDE with a new program in the editor window](new-program-window.png)

  If you have already used the Arduino IDE, your window may have different text. Arduino IDE starts up with the last program file open when you launch the program.



# Install xChip Drivers

XinaBox is not supported "out of the box" by the Arduino IDE. So we will have to install the drivers. Fortunately, it's easy to get up and running.


### Step 1:

Ensure that Arduino IDE is open. On Windows computers click on `File > Preferences`. For Mac users `Arduino > Preferences`.

This will bring up the preferences pane:

![](xinabox-images/arduino-preferences.png)

Now click on the "Additional Board Manager URLs" item, which will bring up a small editing window. Add the following URL to the list.

``http://arduino.esp8266.com/stable/package_esp8266com_index.json``

Your window should look something like this:

![](xinabox-images/arduino-preferences-board-manager.png)

Click OK to add the URL and click OK to accept the changes to your Arduino IDE's preferences.

### Step 2

Now that the Arduino IDE knows where to look for the xChip drivers, it's time to add them.

Click on ```Tools > Board```

![](xinabox-images/arduino-tools-board.png)

Select the `Boards Manager...` from the top of the list.

![](xinabox-images/arduino-board-manager.png)

Type into the search bar `ESP8266` and you will find the ```esp8266 by ESP8266 Community``` item, select `Install` to install the driver.

![](xinabox-images/arduino-board-manager-installing.png)

Start using the new drivers by going to `Tools > Board`, and selecting "Generic ESP8266 Module".

> **Careful**: Make sure you select "Generic ESP8266 Module" not "Generic ESP8265 Module"

When the time comes, select the port that your xChip is connected to under `Tools > Port`.

### Step 3 (Only for Windows 7 and Earlier)

If you are a using Windows 7 or earlier, you will likely need FTDI drivers. These drivers allow the USB control chip in the xChip USB interface to talk to your computer.

Download the latest [FTDI drivers](https://github.com/xinabox/xIP01/blob/master/drivers/FTDI%20Driver%20(CDM_v2.12.00_WHQL_Certified).exe) and install them. Windows 7 users may need to "Run as Administrator"

Once installation is complete, your computer should recognize the xChips when you connect by USB.

# Install xChip Libraries

To use XinaBox, we need to install a library for xChip module. A library is a toolkit for programmers, that includes a set of premade commands to make programming easier and more functional. You only need to install libraries once.

The first library we will install is called xCore and it contains all the code that ties the xChip system together.

## Step 1

Download the library files below. Do not unzip them. 

For Mac users, your default Safari settings may cause downloaded .ZIP files to be automatically unzipped. In that case, your .ZIP file was moved to your Trash Can, and you will need to retrieve it.

[xCore Library](xinabox-libraries/xCore-master.zip)

[xOD01 Library](xinabox-libraries/xOD01-master.zip)

[xSW01 Library](xinabox-libraries/xSW01-master.zip)

[xSL01 Library](xinabox-libraries/xSL01-master.zip)

## Step 2

In the Arduino IDE, select `Sketch > Include Library > Add .ZIP Library...`

It will bring up a window that lets you browse your files. Browse to the location of your `xCore-master.zip` file. Select the file and click "Choose".

![](xinabox-images/arduino-add-library-zip.png)

Arduino will then import the library. To verify installation select `Sketch > Include Library` in the Arduino IDE toolbar and scroll to the bottom of the list. You should now see xCore listed.

Repeat for all of the library files.
