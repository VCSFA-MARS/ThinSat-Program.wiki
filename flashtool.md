# What is the FlashTool?

The FlashTool programs the CW01 xChip to gather data from all of the sensors and send it over WiFi to the Data Dashboard.

The process of using the FlashTool is called 'Flashing'.

## Assemble your XinaBox xChips for Flashing:

To perform the setup you will need the CW01 Programming Assembly we [made in the Quick Start Guide](quick-start#assemble-your-first-xchips). Here are the xChips you need:

| Quantity | xChip | Description      |
|:--------:|-------|------------------|
| 1        | IP01  | USB Module       |
| 1        | CW01  | WiFi Module      |
| 1        | OD01  | Display Module   |
| 2        | ----  | Connector Pieces |


![Flash Setup](startup-guide-images/programming-assembly.jpg)

Click these chips together securely and you're ready to get going. After flashing, you can add sensors and the CW01 will automatically pull data from them!

## Preparing to Flash your xChips

Since we are programming the CW01, we need to put the switches on the IP01 into “programming mode,” which means “B” and “DCE.”

![IP01 and CW01 connected with switches in B and DCE](tutorial-images/banddce.jpg)

First, it is important you ensure that [FTDI drivers are installed](configuration-tools#usb-drivers). The most common and frustrating errors are usually driver related.

You will also need the FlashTool. Use the Configuration Tools page for help installing your [FTDI USB Drivers](configuration-tools#usb-drivers) and downloading the latest version of the [FlashTool](configuration-tools#download-flashtool).

If you have been following the [Quick Start Guide](quick-start), then you already took care of that in an [earlier section](quick-start#computer-setup), so you're ready to start flashing!

## Flashing your xChip

![Animation of the FlashTool](tutorial-images/FlashTool-Start-Flash.gif)

1. Navigate to the folder where you saved the FlashTool.

1. Launch `xinaboxFlashTool.exe`

   Your computer may ask you if you trust the application. Say yes and proceed to the tool.

1. Plug your XinaBox assembly into a USB port on your computer

   The FlashTool will detect the xChips and populate the COM port dropdown.
   > If this doesn't work, try other USB ports

1. Select `XINABOX` from the dropdown.

   This is the firmware for sending data to the ThinSat Space Data Dashboard servers. The other options are not relevant when we're first starting out.

1. With the COM port selected and the XINABOX firmware selected, click the “Flash” button.

   If everything worked, you will see your CW01’s MAC address populate the field in the FlashTool and the progress bar should begin to animate. The light on the IP01 will illuminate blue with flashing red and green as the data is transmitted. 
    
   Flashing the chip may take up to 2 minutes.

   ![Animation showing firmware flash completing successfully.](tutorial-images/FlashTool-Finished-Flash.gif)

1. Once complete, you will see a green checkmark in the lower left-hand corner of the FlashTool window. The CW01 will reboot and start running the new firmware. You will see the OD01 display some information about the chip and the CW01 light will illuminate steady blue.

   That’s it, you’re done! Now your CW01 is set up for lab work or to be a [Ground Station](build-your-ground-station) for a balloon mission.
   
If you're following the [Quick Start Guide](quick-start) you may want to take this opportunity to flash all of your CW01 WiFi modules now. Just click the OD01 and IP01 xChips onto each one of your new CW01 WiFi modules and follow the [Flash your xChips](#flashing-your-xchip) steps again until they're all flashed. 

When you are done flashing your chips, follow [this link back to the Quick Start Guide](quick-start#connect-your-xchips-to-the-internet) to continue. We're more than halfway done!

Non Quick-Starters can jump to [Configure the CW01 for Data Upload](Configure-the-CW01) to learn how to connect your xChips to WiFi and start uploading your data to the Data Dashboard!

## Troubleshooting

The most common issue after drivers is incorrect switch settings on the IP01. Not to worry, if you clicked Flash and the process didn’t start, you can simply flip the IP01 switches while it is plugged in. As soon as the switches are in “B” and “DCE” the flash process will begin.

![](tutorial-images/flashtool-fix-switch-live.gif)
