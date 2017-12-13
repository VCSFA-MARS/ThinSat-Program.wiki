## Table of Contents:
1. [What is the FlashTool?](What-is-the-FlashTool?)
2. [Get FlashTool]
3. [Assembly]
4. [Flash!]
5. [Configure the CW01](Configure-the-CW01)
6. [Configure WiFi connection on the CW01]
7. [Set Up Blynk]
8. [Troubleshooting]

# What is the FlashTool?

***Before beginning the FlashTool Tutorial, make sure that you have completed [configuration](configuration-tools.md) on all computers that will use the FlashTool.***

The FlashTool programs the CW01 xChip to gather data from all of the sensors and send it over WiFi to the Data Dashboard.

The process of using the FlashTool is called 'flashing'.

## Get FlashTool

Now we need to download the [latest version of the FlashTool](https://github.com/xinabox/FlashTool/releases/latest). You can always find the latest release by following [this link](https://github.com/xinabox/FlashTool/releases/latest) to the XinaBox GitHub repository. Download xinaboxFlashTool.exe to your computer and remember where you put it (probably Downloads or your Desktop).

![](startup-guide-images/flashtool-download.png)

> Download the file indicated in the image above  

## Materials

To perform this setup you will need:
1. IP01 xChip- USB module
2. CW01 xChip- WiFi module and processor
3. OD01 xChip- OLED display module
4. 2 connector pieces

After flashing, you can add any sensor and the CW01 will automatically pull data from them!
***

## Assembly

Click your pieces together using the connectors. It should look something like this:

![x-chip test assembly](code-labs/images/first-xchip-test.jpg)

Since we are programming the CW01, we need to put the switches on the IP01 into “programming mode,” which means “B” and “DCE.”

![IP01 and CW01 connected with switches in B and DCE](code-labs/images/banddce.jpg)

## Flashing your CW01

![Animation of the FlashTool](tutorial-images/FlashTool-Start-Flash.gif)

1. Navigate to the folder where you saved the FlashTool.

1. Launch `xinaboxFlashTool.exe`

   Your computer may ask you if you trust the application. Say yes and proceed to the tool.

1. Plug your XinaBox assembly into a USB port on your computer

   The FlashTool will detect the xChips and populate the COM port dropdown.
   > If this doesn't work, try other USB ports
   >
   > It also will not work if you did not complete [configuration](configuration-tools.md)

1. Select `XINABOX` from the dropdown.

   This is the firmware for sending data to the ThinSat Space Data Dashboard servers. The other options are not relevant when we're first starting out.

1. With the COM port selected and the XINABOX firmware selected, click the “Flash” button.

   If everything worked, you will see your CW01’s MAC address populate the field in the FlashTool and the progress bar should begin to animate. The light on the IP01 will illuminate blue with flashing red and green as the data is transmitted.

   Flashing the chip may take up to 2 minutes.

   ![Animation showing firmware flash completing successfully.](tutorial-images/FlashTool-Finished-Flash.gif)

1. Once complete, you will see a green checkmark in the lower left-hand corner of the FlashTool window. The CW01 will reboot and start running the new firmware. You will see the OD01 display some information about the chip and the CW01 light will illuminate steady blue.

   That’s it, you’re done! Now your CW01 is set up for your engineering model or to be a Ground Station for a balloon mission.

*If you're setting up a lot of kits all at once, you may want to take this opportunity to flash all of your CW01 WiFi modules now.*

>It would be valuable to write down the MAC address of each CW01 at this time and number each kit. You will need this information when you are getting data onto the Dashboard later. See our handy [MAC-Address-Log](https://github.com/VCSFA-MARS/ThinSat-Program/blob/master/Teacher%20Resources)



# Connect Your Chip to the Internet

We have made a [handy flowchart](https://github.com/VCSFA-MARS/ThinSat-Program/tree/master/Teacher%20Resources) that will hopefully help with this process.

This step can often be the most challenging stumbling block with schools due to firewalls and other security protocols. Please work with your IT department and check our thorough [Internet Requirements for the ThinSat program](internet/ThinSat-Internet-Requirements.md) page if you have not already.

## Configuring the CW01

In these steps we are going to log onto your CW01 xChip and configure it to connect to WiFi. You must do this individually for each XinaBox Kit.

The CW01 xChip is the processor and WiFi module for your xSystem. Measurements from your sensors are gathered, bundled into data packets, and uploaded to the Data Servers over a WiFi internet connection.

This page will take you through logging onto your CW01 to connect to the internet and upload data successfully.

### Step 1: Power your CW01

Power your xChips by plugging them into a computer's USB port.

As soon as it is powered, the CW01 will standby to be configured. If your CW01 has been configured previously it will wait for 30 seconds and then resume with its last settings.

While it is waiting to be configured, the CW01 will illuminate a solid blue LED and the OD01 screen will show a message like this:

```   
    MAC:5C:CF:7F:A4:0E
    ------------------
    Connect to Hotspot:
     XINABOX_10755086
    Password is:
     password
    In your browser:
     192.168.4.1
```

![](tutorial-images/cw01-config-hotspot-display2.png)

### Step 2: Connect to your CW01's configuration hotspot

While the blue LED is on, your CW01 is creating its own WiFi hotspot for you. You may use any WiFi enabled device, including your phone or a tablet. This demonstration will be with a laptop, but the steps are the same.

1.   Open your computer (or phone's) WiFi manager and look for a network that starts with `XINABOX` - it will match the name on your OD01 Display.

![WiFi menu with XINABOX_10755086 listed](tutorial-images/cw01-config-wifi-menu.png)

2. Select your XINABOX WiFi network.

   Your device will connect to the CW01. After connection is established, you will be prompted for a password.

   >If your CW01's blue LED went out (you left Configuration Mode) before you were able to connect, don't worry. Just power cycle your xChips and try again.

3. Enter `password` in the Password field and join the network.

![WiFi connection screen password entry. The Password is "password"](tutorial-images/cw01-config-password-entry.png)

>This process disconnects you from the internet and logs you onto the CW01 xChip

### Step 3: Use the CW01 Configuration Webpage

Once you join your CW01's the XINABOX WiFi network, most devices will automatically take you to the configuration web interface.

![](tutorial-images/cw01-config-web-interface-main.png)

If this doesn't pop up automatically in your web browswer, have no fear!

   1.  Open a browser
   2.  Type `192.168.4.1` in the address bar and hit enter.
   3.  Go to the address. It will open the same page.


You will be presented with 5 menu options:

* Configure Device
* Configure Blynk
* Configure WiFi
* Info
* Reset

We will start with `Configure Device`.

### Configure Device Menu

Click "Configure Device" to bring up the following menu:

![](tutorial-images/cw01-config-web-interface-configure-device.png)

This page sets the identification information for your XinaBox Kit. The *most important* field in this screen is `Index*`

#### Index*

`Index*` is used by the Data Dashboard to identify what data is coming from the ThinSat Program.

Set this field to `smallsat`

#### Organization*

This field identifies your school. Set it to the name provided to you in your getting started packet.

#### Device Name*

The Device Name field identifies uniquely identifies your particular CW01 with a human readable name. Pick something descriptive like "MSU Kit 1" or "MSU Ground Station".

#### Remaining Fields

The other fields are not required, but it is nice to fill them in.  Note that altitude is in meters.

Fill out the fields and click "Save" at the bottom of the page. You may have to scroll down to see the "Save" option.

![CW01 Configured for Morehead State University with GPS coordinates for the Space Science Center](tutorial-images/cw01-config-device-config.png)

Try: [www.whataremycoordinates.com](https://www.whataremycoordinates.com/) to get your latitude and longitude.

### Configure WiFi

Click the Configure WiFi option and you will be presented with the following screen:

![](tutorial-images/cw01-config-web-interface-wifi.png)

This is where we tell the CW01 what internet connection it will use to upload data to the Data Dashboard Servers.

If this is CW01 is intended to be used in the ground station of a balloon flight, consider what internet connection will be available during the mission.

* Will you have a stationary ground station at your school, connected to your school's WiFi?
* Will you have a mobile ground station that needs a WiFi hotspot from a cell phone?

Select the WiFi network you wish to use from the list, or type the SSID into the field.

Enter the password and click "Save." You will be presented with the following screen:

![](tutorial-images/cw01-config-saved.png)

## Connecting to the Server

Once you clicked save in the step above, your CW01 will save your configuration and attempt to connect to the Data Dashboard using the WiFi internet connection you specified above.

When your CW01 connects successfully, the LED will turn GREEN and you will see a new message on your OD01, indicating the Device Name (for easy ID when you have multiple chips running) and several sensor parameters.

![](tutorial-images/cw01-config-connected.png)

Congratulations! You have an active connection to the Data Dashboard.

If you are following the Quick Start Guide, follow [this link back to the Quick Start Guide](quick-start#data-dashboard) to continue. We're almost done!

### Configure Blynk

Once you save Device Configuration, you will come to a menu with fewer options.

![](tutorial-images/cw01-config-web-interface-menu2.png)

If you are following the [Quick Start Guide](quick-start), running experiments in a classroom, or are not planning to use the CW01 as part of a ground station you can [skip Configure Blynk](#configure-wifi) and proceed directly to Configure WiFi.

Blynk configuration is required to operate the "burn wire" module and to get live GPS maps during balloon flights. Click "Configure Blynk" and you will be brought to the following menu:

![](tutorial-images/cw01-config-web-interface-blynk.png)

You may have noticed that `Blynk Server` and `Server Port` are both pre-populated and can't be edited. These settings point to the dedicated XinaBox/ThinSat Program Blynk server.

You will need to enter your Blynk Authentication Token. This is a long string of letters and numbers that was given to you when you created your Blynk account. It is easiest to copy/paste this from your email or your Blynk app.

> **NOTE:** Once this is configured, your CW01 will respond to Blynk commands from whatever account is associated with the Authentication Token you have entered. Be sure to consider whose account will be controlling the CW01 during a mission during this configuration.

After your token has been entered, click "Save" and you will be presented with only one option:

![](tutorial-images/cw01-config-web-interface-menu3.png)

Can you guess what we're going to do?



## Additional Reading

Creating a ground station with your CW01 and your CR03

Viewing your data on the Data Dashboard

## Troubleshooting

The most common issue after drivers, is incorrect switch settings on the IP01. Not to worry, if you clicked Flash and the process didn’t start, you can simply flip the IP01 switches while it is plugged in. As soon as the switches are in “B” and “DCE” the flash process will begin.

![](tutorial-images/flashtool-fix-switch-live.gif)
