# Getting the Tools You Need 
 
This tutorial will show you how to download the drivers, tools, and firmware you will need to get up and running. If that sounds like a lot, don't worry. We only need these few things: 
 
1. [USB Drivers](#usb-drivers), to let you program your XinaBox chips 
2. [Firmware Updater for the XinaBox Wi-Fi chip](#download-flashtool) (called FlashTool) 
3. [Firmware Updater for the XinaBox Radio Module](#download-xloader) (called XLoader) 
4. [Firmware files for the Radio Modules](download-firmware-files) (lets you select the frequency you use) 
 
# USB Drivers 
 
The XinaBox kit uses a special USB interface chip called the IP01 for power and programming. We will need FTDI Virtual Com Port drivers to make this work. Most new operating systems have these installed by default, but we recommend installing the latest version to prevent issues in later steps.  

1. Download the latest FTDI Virtual COM Port Drivers Installer:

   * [Windows Drivers](http://www.ftdichip.com/Drivers/CDM/CDM21228_Setup.zip)
   * [Mac Drivers](http://www.ftdichip.com/Drivers/VCP/MacOSX/FTDIUSBSerialDriver_v2_4_2.dmg)


2. Unzip the driver installer, open it, and follow the installation prompts.

![](startup-guide-images/ftdi-driver-install.gif)

   > Windows 7 users may need to right click the installer and select "Run as Administrator" to allow the installer to run. If your computer says you don't have correct privileges, you may need to speak to your IT department to have them install the drivers.

That's it for drivers!

# Download FlashTool

Now we need to download the [latest version of the FlashTool](https://github.com/xinabox/FlashTool/releases/latest). You can always find the latest release by following [this link](https://github.com/xinabox/FlashTool/releases/latest) to the XinaBox GitHub repository. Download xinaboxFlashTool.exe to your computer and remember where you put it (probably Downloads or your Desktop).

![](startup-guide-images/flashtool-download.png)

> Download the file indicated in the image above  

# Download xLoader



Your CR03 radio modules come with no program loaded. Before you can use them, you will need to "flash" them with a program that tells them what frequency to use and how to communicate with the xChips.

XinaBox has made a special tool for flashing the radio modules that makes this an easy process.

1. Download the latest version of the `xLoader.zip` programming tool from the [XinaBox GitHub Repository](https://github.com/xinabox/xLoader/releases/latest) .

  ![](startup-guide-images/xloader-download.png)

2. Download the file `xLoader.zip`  

3. Unzip `xLoader.zip`. You will now have a folder called xLoader

## Download Firmware Files

   When you follow the link above, you will notice that there are many files listed with names like `CR03_BootCamp_Firmware_V1.200_20170813_913.0MHz.hex`

   These are the firmware files that let you select which frequency your CR03 Radio Module will use. If you are going to fly more than one balloon mission at once, you can flash each unique pair of CR03s with a different firmware file to make sure they can run at the same time without transmitting over each other.

1. Download all the firmware files for the different frequencies and put them in a folder you can find later. We will use these files to set the radio frequency for our balloon missions!


# Next Steps

That's it, you have all the tools you need now. Head [back to the quick start guide](quick-start#four-steps-to-get-started) and you're ready to go to the next step!