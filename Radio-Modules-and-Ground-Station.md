# Radio Modules and Ground Station

When it is time to fly your balloon mission, you will need a way to get the data from your xChips on the balloon to the Data Dashboard servers. How will we do it?

You will make a ground station that talks to the xChips on your balloon over radio, and connects to the data servers over a WiFi internet connection. Pretty slick, right? Ok, so what do we need to do to get up and running?

## Overview

There are only a few basic pieces required:

* 2 x **CR03 Radio Modules** (one for the balloon and one for the ground station)
* 1 x **CW01 WiFi Module** for the ground station

![](startup-guide-images/xloader-radio-modules.jpg)

When you build your weather science payload, you will need to add a CR03 Radio Module to your collection of sensors, along with a battery power module and a burn wire module. More on that later.

The radio module on your science payload needs to be able to communicate with the radio module on your ground station. To do that, we will need to program both CR03 Radio Modules to use the same frequency.

## Setup

Take one IP01 and one CR03 and click them together securely. 

Your IP01 switches need to be in a different position than the CW01 for programming. Set the switches to "B" and "DTE"


## Programming the CR03

Your CR03 radio modules come with no program loaded. Before you can use them, you will need to "flash" them with a program that tells them what frequency to use and how to communicate with the xChips.

XinaBox has made a special tool for flashing the radio modules that makes this an easy process.

1. Download the latest version of the [xLoader.zip ](https://github.com/xinabox/xLoader/releases/latest) programming tool from the XinaBox GitHub Repository.

   When you follow the link above, you will notice that there are many files listed with names like `CR03_BootCamp_Firmware_V1.200_20170813_913.0MHz.hex`
   
   These are the firmware files that let you select which frequency your CR03 Radio Module will use. If you are going to fly more than one balloon mission at once, you can flash each pair of CR03s with a different firmware file to make sure they can run at the same time without confusing each other.

2. Download a firmware file for the frequency you want to use.

![](tutorial-images/xloader-demo.gif)
   
3. Unzip XLoader.zip and open the XLoader folder you extracted.

   You will see several files and folders. If you see a .DS_Store or any other odd looking folders, don't worry, you can ignore them.
   
   The file we care about is XLoader.exe, inside the XLoader folder.
   
4. Run XLoader.exe

   A small application will open with a few fields. 
   
5. Select the firmware file you downloaded earlier.

6. Select CR03 from the dropdown.

   CR01 may be selected by default. Use the dropdown to pick the CR03 Radio Module.

7. Ensure the correct COM port is selected

   If the CR03 and IP01 are plugged in when you launch the program, the COM port should be automatically populated. If not, plug the IP01 into one of your USB ports and then the COM port should become available in the dropdown.
   
8. Click "Upload"

   This may take a minute or two to complete. The animation above has been edited for brevity. Once the upload completes, the status bar in the bottom left will switch from "Uploading..." to something like "27731 bytes uploaded."

9. Repeat these steps with your second CR03 module.

   Remember, you need a pair of CR03s that have been flashed with the same firmware file.
   
## Assemble Your Ground Station

If you have already flashed your CW01 and configured it to upload data to the dashboard, then you are ready to make your functioning ground station. You will need one each of the following:

* CR03
* CW01
* OD01
* IP01

Click them together firmly. Pick an orientation for the OD01 that allows you to read the screen easily when the IP01 is plugged into your power source.

This is your ground station. You may power it with a USB charging adapter or a computer's USB port. All data and communications are through WiFi and the Radio Modules.







