**NOTE:** This is a work in progress

The CW01 Wi-Fi Module is based on the ESP8266 Chip, which has the following Wi-Fi characteristics:

* 802.11 b/g/n protocol
* Wi-Fi 2.4 GHz, support WPA/WPA2

You will need to provide a Wi-Fi hotspot with WPA/WPA2 security.

The following servers and ports need to be reachable over this Wi-Fi hotspot

| Server Address   | Ports                  |
|------------------|------------------------|
| mqtt.xinabox.cc  | tcp 1883               |
| link.xinabox.cc  | tcp & udp 8441-8443    |