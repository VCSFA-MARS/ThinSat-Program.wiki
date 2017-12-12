**NOTE:** This is a work in progress

# Network Requirements for the ThinSat Program

This page is intended to be used as a resource by your IT department to help them get everything setup for the ThinSat program.

## Wi-Fi Internet Connection

The CW01 Wi-Fi Module is based on the ESP8266 Chip, which has the following Wi-Fi characteristics:

* 802.11 b/g/n protocol
* Wi-Fi 2.4 GHz, support WPA/WPA2

You will need to provide a Wi-Fi hotspot with WPA/WPA2 security. When the students use the kits, they will:

1. Connect to their xChip
2. Select the appropriate Wi-Fi SSID
3. Enter a password to configure their xChips

The CW01 Wi-Fi module does not currently support captive portals.

## Whitelisting

If your network uses captive portal authentication, and you are not able to supply a WPA/WPA2 hotspot for classroom use, whitelisting the XinaBox kits is a viable option.

Each CW01 has a MAC address that can be found in a variety of ways:

* Displayed while flashing the CW01, using the FlashTool
* Displayed in the configuration webpage on the CW01's "Setup" webpage.
   1. Power on a flashed CW01 and its status LED will illuminate blue
   2. The CW01 is broadcasting a Wi-Fi hotspot with a name like `XINABOX_12345678`
   3. Connect to `XINABOX_12345678` with any computer or cell phone while the LED is blue (powercylce the CW01 if you miss it). The password is `password`
   4. You will be redirected to the setup page. (If that fails, go to 192.168.4.1)
* Displayed on the OD01 Display Module when connected to a CW01 that has been flashed.
* Displayed on the FlashTool program when flashing a CW01



The following servers and ports need to be reachable over this Wi-Fi hotspot

| Server Address   | Ports                  |
|------------------|------------------------|
| mqtt.xinabox.cc  | tcp 1883               |
| link.xinabox.cc  | tcp & udp 8441-8443    |

> Note: Future versions of the XinaBox firmware will support communication on port 80, which should eliminate this issue.
