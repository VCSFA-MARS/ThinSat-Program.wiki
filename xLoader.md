# Flashing the CR03 Radio Modules with xLoader

When it is time to fly your balloon mission, you will need a way to get the data from your xChips on the balloon to the Data Dashboard servers. How will we do it?

You will make a ground station that talks to the xChips on your balloon over radio, and connects to the data servers over a WiFi internet connection. Pretty slick, right? Ok, so what do we need to do to get up and running?



## Materials

To perform the setup you will need:
1. IP01 xChip- USB module
2. CW01 xChip- WiFi module and processor
3. 2 x CR03 xChip- Radio module (One for the balloon, one for the ground station)
5. 1 Connector piece
***

Take one IP01 and one CR03 and click them together securely.

We will program both Radio Modules and later, when you build your WeatherSat, you will add one of these CR03 Radio Modules to the science payload.

![](startup-guide-images/xloader-radio-modules.jpg)



## Setup

Take one IP01 and one CR03 and click them together securely.

Your IP01 switches need to be in a different position than the CW01 for programming. Set the switches to "A" and "DCE"

![A and DCE](code-labs/images/aanddce.jpeg)

## Programming the CR03

[Download xLoader](https://github.com/VCSFA-MARS/ThinSat-Program/wiki/configuration-tools#download-xloader) and the [firmware files](https://github.com/VCSFA-MARS/ThinSat-Program/wiki/configuration-tools#download-firmware-files) you are using if you haven't already done so.
  
1. Unzip XLoader.zip and open the XLoader folder you extracted.

  ![](tutorial-images/xloader-demo.gif)

1. Run XLoader.exe

   A small application will open with a few fields.

5. Select the firmware file you downloaded earlier.

6. Select CR03 from the dropdown.

   CR01 may be selected by default. Use the dropdown to pick the CR03 Radio Module.

7. Ensure the correct COM port is selected

   If the CR03 and IP01 are plugged in when you launch the program, the COM port should be automatically populated. If not, plug the IP01 into one of your USB ports and then the COM port should become available in the dropdown.

8. Click "Upload"

   This may take over a minute or two to complete. The animation above has been edited for brevity. Once the upload completes, the status bar in the bottom left will switch from "Uploading..." to something like "27731 bytes uploaded."

9. Repeat these steps with your second CR03 module.

   Remember, you need a pair of CR03s that have been flashed with the same firmware file.
