# What is the FlashTool?

The FlashTool programs the CW01 xChip to gather data from all of the sensors and send it over WiFi to the Data Dashboard.

The process of using the FlashTool is called 'Flashing'.

## Assemble your XinaBox xChips for Flashing:

To perform the setup you will need:
1. IP01 xChip- USB module
2. CW01 xChip- WiFi module and processor
3. OD01 xChip- OLED display module
5. 2 Connector pieces

After flashing, you can add sensors, and the CW01 will automatically pull data from them!
***

![Flash Setup](tutorial-images/hello-world.png)

Click these chips together securely and you're ready to get going!

Since we are programming the CW01, we need to put the switches on the IP01 into “programming mode,” which means “B” and “DCE.”

![IP01 and CW01 connected with switches in B and DCE](tutorial-images/banddce.jpg)

## Preparing to Flash your xChips

First, it is important you ensure that [FTDI drivers are installed](https://github.com/VCSFA-MARS/ThinSat-Program/wiki/xchip-setup#install-xchip-drivers). The most common and frustrating errors are usually driver related.

Now we need to download the [latest version of the FlashTool](https://github.com/xinabox/FlashTool/releases/latest). You can always find the latest release by following [this link](https://github.com/xinabox/FlashTool/releases/latest) to the XinaBox GitHub repository. Download xinaboxFlashTool.exe to your computer and remember where you put it (probably Downloads or your Desktop).


## Flashing your xChip

![Animation of the FlashTool](tutorial-images/FlashTool-Start-Flash.gif)

1. Launch `xinaboxFlashTool.exe`

   Your computer may ask you if you trust the application. Say yes and proceed to the tool.

1. Plug your xSystem into a USB port on your computer

   The FlashTool will detect the xChips and populate the COM port dropdown.
   > If this doesn't work, try other USB ports

1. Select `XINABOX` from the dropdown.

   This is the firmware for sending data to the Data Dashboard servers. The other options are not relevant.

1. With the COM port selected and the XINABOX firmware selected, click the “Flash” button.

   If everything worked, you will see your CW01’s MAC address populate the field in the FlashTool and the progress bar should begin to animate. Flashing the chip may take up to 2 minutes.

   ![Animation showing firmware flash completing successfully.](tutorial-images/FlashTool-Finished-Flash.gif)

1. Once complete, you will see a green checkmark in the lower left-hand corner of the FlashTool window.

   That’s it, you’re done! Now your CW01 is set up for lab work or to be a ground station for a balloon mission.

Jump to [Configure the CW01 for Data Upload](Configure-the-CW01) to learn how to connect your xChips to WiFi and start uploading your data to the Data Dashboard!

## Troubleshooting

The most common issue after drivers is incorrect switch settings on the IP01. Not to worry, if you clicked Flash and the process didn’t start, you can simply flip the IP01 switches while it is plugged in. As soon as the switches are in “B” and “DCE” the flash process will begin.

![](tutorial-images/flashtool-fix-switch-live.gif)
