# Configuring the CW01

The CW01 xChip is the processor and Wi-Fi module for your xSystem. Measurements from your sensors are gathered, bundled into data packets, and uploaded to the Data Servers over a Wi-Fi internet connection.

This page will take you through configuring your CW01 to connect to the internet and upload data successfully.

## FlashTool Setup

If you haven't already flashed your xChips, please go back to the [FlashTool Tutorial](flashtool.md) and come right back!

To perform the setup you will need:
1. IP01 xChip- USB module
2. CW01 xChip- Wi-Fi module and processor
3. OD01 xChip- OLED display module
4. SW01 xChip- Humidity, Pressure, and Temperature Sensor
5. SL01 xChip- Light Sensor
5. 5 Connector pieces
***

![Total Setup](tutorial-images/5-chips.jpg)

Click these chips together securely and you're ready to get going!



## Configuring your CW01

### Step 1: Powering your CW01

Power your xChips by plugging them into a computer's USB port or a USB charging brick.

As soon as it is powered, the CW01 will standby to be configured. If your CW01 has been configured previously it will wait for 30 seconds and then resume with its last settings.

While it is waiting to be configured, the CW01 will illuminate a solid blue LED and the OD01 screen will show a message like this:

```   
    MAC:5C:CF:7F:A4:0E
    ------------------
    Connect to Hotspot:
     XINABOX_10755086
    Password is:
     passwordWi-Fi
    In your browser:
     192.168.4.1
```

![](tutorial-images/cw01-config-hotspot-display2.png)

### Step 2: Connect to your CW01's configuration hotspot

While the blue LED is on, your CW01 is creating its own Wi-Fi hotspot for you. You may use any Wi-Fi enabled device, including your phone or a tablet. This demonstration will be with a laptop, but the steps are the same.

1.   Open your computer or phone's Wi-Fi manager and look for a network that starts with `XINABOX` - it should match the name on your OD01 Display.

![Wi-Fi menu with XINABOX_10755086 listed](tutorial-images/cw01-config-wifi-menu.png)

2. Select the XINABOX Wi-Fi network.

   Your device will connect to the CW01. After connection is established, you will be prompted for a password.

   If your CW01's blue LED went out (left Configuration Mode) before you were able to connect, don't worry. Just power cycle your xChips and try again.

3. Enter `password` in the Password field and join the network.

![Wi-Fi connection screen password entry. The Password is "password"](tutorial-images/cw01-config-password-entry.png)

## Use the CW01 Configuration Webpage

Once you join your CW01's the XINABOX Wi-Fi network, most devices will automatically take you to the configuration web interface.

![](tutorial-images/cw01-config-web-interface-main.png)

If this doesn't pop up automatically, have no fear!

   1.  Open a browser
   2.  Type `192.168.4.1` in the address bar and and hit enter.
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

This page sets the identification information for your CW01. The *most important* field in this screen is `Index*`

#### Index*

`Index*` is used by the Data Dashboard to identify what data is coming from the ThinSat Program.

Set this field to `smallsat`

#### Organization*

This field identifies your school. Set it to the name provided to you in your getting started packet.

If you are testing, pick an appropriate descriptor, like `MARS`, or `MSU`.

#### Device Name*

The Device Name field identifies uniquely identifies your particular CW01 with a human readable name. Pick something descriptive. If this is the CW01 from a ground station, perhaps call it "MARS GS1"

#### Remaining Fields

The other fields are not required, but it is nice to fill them in.  Note that altitude is expected to be in meters.

Fill out the fields and click "Save" at the bottom of the page. You may have to scroll down to see the "Save" option.

![CW01 Configured for Morehead State University with GPS coordinates for the Space Science Center](tutorial-images/cw01-config-device-config.png)


### Configure Blynk

Once you save Device Configuration, you will come to a menu with fewer options.

![](tutorial-images/cw01-config-web-interface-menu2.png)

If you are following the [Quick Start Guide](quick-start), running experiments in a classroom, or are not planning to use the CW01 as part of a ground station you can [skip Configure Blynk](#configure-wifi) and proceed directly to Configure Wi-Fi.

Blynk configuration is required to operate the "burn wire" module and to get live GPS maps during balloon flights. Click "Configure Blynk" and you will be brought to the following menu:

![](tutorial-images/cw01-config-web-interface-blynk.png)

You may have noticed that `Blynk Server` and `Server Port` are both pre-populated and can't be edited. These settings point to the dedicated XinaBox/ThinSat Program Blynk server.

You will need to enter your Blynk Authentication Token. This is a long string of letters and numbers that was given to you when you created your Blynk account. It is easiest to copy/paste this from your email or your Blynk app.

> **NOTE:** Once this is configured, your CW01 will respond to Blynk commands from whatever account is associated with the Authentication Token you have entered. Be sure to consider whose account will be controlling the CW01 during a mission during this configuration.

After your token has been entered, click "Save" and you will be presented with only one option:

![](tutorial-images/cw01-config-web-interface-menu3.png)

Can you guess what we're going to do?

### Configure Wi-Fi

Click the `Configure WiFi` option and you will be presented with the following screen:

![](tutorial-images/cw01-config-web-interface-wifi.png)

This is where we tell the CW01 what internet connection it will use to upload data to the Data Dashboard Servers.

If this is CW01 is intended to be used in the ground station of a balloon flight, consider what internet connection will be available during the mission.

* Will you have a stationary ground station at your school, connected to your school's Wi-Fi?
* Will you have a mobile ground station that needs a Wi-Fi hotspot from a cell phone?

Select the Wi-Fi network you wish to use from the list, or type the SSID into the field.

Enter the password and click "Save." You will be presented with the following screen:

![](tutorial-images/cw01-config-saved.png)

## Connecting to the Server

Once you clicked save in the step above, your CW01 will save your configuration and attempt to connect to the Data Dashboard using the Wi-Fi internet connection you specified above.

When your CW01 connects successfully, the LED will turn GREEN and you will see a new message on your OD01, indicating the Device Name (for easy ID when you have multiple chips running) and several sensor parameters.

![](tutorial-images/cw01-config-connected.png)

Congratulations! You have an active connection to the Data Dashboard.

If you are following the Quick Start Guide, follow [this link back to the Quick Start Guide](quick-start#data-dashboard) to continue. We're almost done!

## Additional Reading

Creating a ground station with your CW01 and your CR03

Viewing your data on the Data Dashboard
