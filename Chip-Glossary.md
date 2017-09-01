To be filled



| xChip | Name and XinaBox Link | Description          | Technical Datasheet |
|-------|------|-------------------|---------|
| <img src="xinabox-images/CW01.png" width="300" align="center"> |[CW01](https://wiki.xinabox.cc/CW01)  | WiFi module and processor. | [xCore]   |
| <img src="xinabox-images/OD01.png" width="300" align="center"> |[OD01](https://wiki.xinabox.cc/OD01)  | OLED display module.       | [xOD01]  |
| <img src="xinabox-images/SW01.png" width="300" align="center"> |[SW01](https://wiki.xinabox.cc/SW01)  | Weather sensor module.     | [BME280 Environmental Sensor](https://cdn-shop.adafruit.com/datasheets/BST-BME280_DS001-10.pdf)  |
| <img src="xinabox-images/SL01.png" width="300" align="center"> |[SL01](https://wiki.xinabox.cc/SL01)  | Light sensor module.       | [Lux Sensor](https://media.digikey.com/pdf/Data%20Sheets/Austriamicrosystems%20PDFs/TSL4531.pdf) / [UV Sensor](http://www.vishay.com/docs/84304/veml6075.pdf) |
| <img src="xinabox-images/IP01.png" width="300" align="center"> |[IP01](https://wiki.xinabox.cc/IP01)  | USB Interface Module.      | [None]    |
| <img src="xinabox-images/OC01.jpg" width="300" align="center"> |[OC01](https://wiki.xinabox.cc/OC01) | Burn Wire     | [None]    |
| <img src="xinabox-images/SI01.jpg" width="300" align="center"> |[SI01](https://wiki.xinabox.cc/SI01) | USB Interface Module.      | [None]    |
| <img src="xinabox-images/SN01.jpg" width="300" align="center"> |[SN01](https://wiki.xinabox.cc/SN01) | USB Interface Module.      | [None]    |
| <img src="xinabox-images/CR03.jpg" width="300" align="center"> |[CR03](https://wiki.xinabox.cc/CR03) | USB Interface Module.      | [None]    |

### Datasheets

When working with electronics, the *datasheet* of the device becomes one of our most useful tools. A datasheet is a document that provides technical specifications and other key details for a product. In the case of our SL01 xChip, a datasheet may tell us the range of measurements, power requirements, or how it communicates with other devices. You don't need to know everything on a datasheet to use the component, but they can be helpful if you run into problems.


## [Controllers](#controllers-1)

* [CR01 CR02 CR03](#chip-cr01cr02cr03)
* [CW01](#chip-cw01)

## [Sensors](#sensors-1)
## [Output](#output-1)
## [Power](#power-1)

***

# Controllers

* [CR01 CR02 CR03](#chip-cr01cr02cr03)
* [CW01](#chip-cw01)

## ☒CHIP CR01/CR02/CR03

![CW01 Chip](xinabox-images/CW01.png)

> CR01 = 433.92 MHz
> CR02 = 868 MHz
> CR03 = 915 MHz

### General Description
The SX1276/77/78/79 transceivers feature the LoRa™ long
range modem that provides ultra-long range spread
spectrum communication and high interference immunity
whilst minimising current consumption.

Using Semtech’s patented LoRa™ modulation technique
SX1276/77/78/79 can achieve a sensitivity of over -148dBm
using a low cost crystal and bill of materials. The high
sensitivity combined with the integrated +20 dBm power
amplifier yields industry leading link budget making it
optimal for any application requiring range or robustness.

LoRa™ provides significant advantages in both blocking
and selectivity over conventional modulation techniques,
solving the traditional design compromise between range,
interference immunity and energy consumption.

These devices also support high performance (G)FSK
modes for systems including WMBus, IEEE802.15.4g. The
SX1276/77/78/79 deliver exceptional phase noise,
selectivity, receiver linearity and IIP3 for significantly lower
current consumption than competing devices.

### Setup Tips

You will need the [xLoader](https://github.com/xinabox/xLoader) to program your CR0x radio module. Be sure to download the appropriate [binary file for the specific frequency](https://github.com/xinabox/xLoader/releases/latest) you plan to use.
> Both the remote and ground station radio module will need to be flashed with the same binary file or they will not be able to communicate with each other.

### Key Features
- LoRaTM Modem
- 168 dB maximum link budget
- +20 dBm - 100 mW constant RF output vs. V supply
- +14 dBm high efficiency PA
- Programmable bit rate up to 300 kbps
- High sensitivity: down to -148 dBm
- Bullet-proof front end: IIP3 = -11 dBm
- Excellent blocking immunity
- Low RX current of 9.9 mA, 200 nA register retention
- Fully integrated synthesizer with a resolution of 61 Hz
- FSK, GFSK, MSK, GMSK, LoRaTMand OOK modulation
- Built-in bit synchronizer for clock recovery
- Preamble detection
- 127 dB Dynamic Range RSSI
- Automatic RF Sense and CAD with ultra-fast AFC
- Packet engine up to 256 bytes with CRC
- Built-in temperature sensor and low battery indicator

### Requirements
- Installation of the Arduino IDE 1.8.1 from the [Arduino Website](https://www.arduino.cc/en/main/software)
- Installation of the RadioHead
- ☒CHIP [Core Library](https://github.com/xinabox/xCore)
- ☒CHIP CR01/CR02/CR03

### Installation Guide
To install the libraries please followed the guide provided on the [Arduino Website](https://www.arduino.cc/en/Guide/Libraries) under "**Importing a .zip Library**".


## ☒CHIP CW01

### General Description

This ☒CHIP forms part of the core modules and is equipped with WiFi.

The CW01 ☒CHIP is housed in an extremely compact 2U×2U ☒CHIP with three connection ports.

## Key  Features

- IEEE802.11 b / g / n
- Complete TCP / IP protocol stack
- WiFi @ 2.4 GHz supports WPA / WPA2 security modes
- Based on ESP-12-F
- Built-board PCB antenna
- 4M bytes SPI Flash for programming.

NASA/DOD TRL level 6 and RoSH compliant.
This ☒CHIP is included in the DemoKit.

### Installation Guide

A simple to understand guide on how to bring support for CW01 module into the Arduino environment can be found on the [ESP8266 Community Forum](https://github.com/esp8266/Arduino) github.

To install the ☒CHIP libraries please followed the guide provided on the [Arduino Website](https://www.arduino.cc/en/Guide/Libraries) under "**Importing a .zip Library**".

### Requirements

- Installation of the Arduino IDE 1.8.1 from the [Arduino Website](https://www.arduino.cc/en/main/software)
- Installation of the [ESP8266 Arduino Core](https://github.com/esp8266/Arduino)
- ☒CHIP [Core Library](https://github.com/xinabox/xCore)
- ☒CHIP CW01






***

# Sensors

***

# Output

***

# Power
