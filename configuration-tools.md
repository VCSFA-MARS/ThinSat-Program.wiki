# Getting the Tools You Need

These instructions are to get your computer prepared to communicate with the hardware in the ThinSat Program.
The additional software you need to install are outlined in later tutorials.

  1. [FTDI Drivers](#USB-drivers)
  2. [FlashTool Tutorial](flashtool) (WiFi Module)
  3. [xLoader Tutorial](xLoader) (Radio Modules)
  4. [Arduino IDE](xChip-Setup) (Used for programming labs)

# USB Drivers

Now we will install FTDI Virtual Com Port drivers to allow the USB interface chip (IP01) to talk to your computer. Most new operating systems have these installed by default, but we recommend installing the latest version to prevent issues in later steps.  

1. Select the appropriate driver package for your combination of operating system and hardware.

  * [Windows Drivers](http://www.ftdichip.com/Drivers/CDM/CDM21228_Setup.zip)
  * [Mac Drivers](http://www.ftdichip.com/Drivers/VCP/MacOSX/FTDIUSBSerialDriver_v2_4_2.dmg)

2. Unzip the driver installer, open it, and follow the installation prompts.

  Windows 7 users may need to right click the installer and select "Run as Administrator" to allow the installer to run.

  Once installation is complete, your computer should recognize the xChips when you connect by USB.

  ![](startup-guide-images/ftdi-driver-install.gif)

   > Windows 7 users may need to right click the installer and select "Run as Administrator" to allow the installer to run. If your computer says you don't have correct privileges, you may need to speak to your IT department to have them install the drivers.
