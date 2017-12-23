# Standard Troubleshooting Steps

Please direct all issues to the Space Data Dashboard forums, and check for solutions there as well if you do not see your issue below. If you solve a problem and do not see it documented, please post something on the forums, so that we can build a large set of resources.

For troubleshooting the coding tutorials go [here](code-labs\code-Troubleshooting)

***

When you communicate issues to the ThinSat program, these are the generic steps we will have you perform.

1. Turn it off and turn it back on.

2. Check that your XinaBox Kits are assembled correctly

   1. The Engineering model has all sensors, a CW01, and does not have a CR03 (radio module)
   2. The  [Ground Station](build-your-ground-station) has a CW01 and a CR03
   3. The [WeatherSat](build-your-weathersat) does NOT have a CW01, and you must have all sensors attached.

3. [Reflash your CW01](flashtool)

   2. Ensure you are using the newest version of FlashTool
   3. Test that data is getting to the dashboard.

4. [Rerun xLoader on your CR03 xChips](xloader)
   
   1. Ensure you are using the newest version of xLoader

# Common Issues and Quick Fixes

* Not using Chrome Browser with the Space Data Dashboard. This can prevent the registration of MAC addresses.

# More Issues

### During Assembly:

|Symptom| Possible Problem |Possible Fix| Steps to Remedy |
|-------|------------------|------------|-----------------|
|I can't connect my xChips together. They're too tight! | The xChips are new | Push with more force | The new chips can be difficult to put together until they wear down. |
| - | The Slots are not aligned properly | Double check that the pieces line up properly | Rotate pieces until they are in a valid configuration and try again|
| There are extra pieces of plastic on my xChips!| The xChips are new | Snap these pieces off |During manufacturing there are extra pieces of plastic, these are waste. |

### During Flashing:

|Symptom| Possible Problem |Possible Fix| Steps to Remedy |
|-------|------------------|------------|-----------------|
| When I hit 'Flash' on the FlashTool, Nothing happens| Switches are in the wrong position | Put switches in B and DCE position |  ![](tutorial-images/flashtool-fix-switch-live.gif)|
| - | FTDI Driver is not installed | Download and install the FTDI drivers | [Configuration Tools](configuration-tools)  |

### WiFi Connection

Please review the [Internet Requirements Guide](internet\ThinSat-Internet-Requirements) first

|Symptom| Possible Problem |Possible Fix| Steps to Remedy |
|-------|------------------|------------|-----------------|
| | | | | |

### Getting Data on the Dashboard:

|Symptom| Possible Problem |Possible Fix| Steps to Remedy |
|-------|------------------|------------|-----------------|
| Data isn't making it to the data dashboard, but I have an active Wifi connection and Radio connection | Data is getting 'stuck' in the MQTT server | Index* isn't `smallsat`| [Reflash](flashtool) the CW01 and make sure that Index* is typed correctly |

### Radio module and xLoader

|Symptom| Possible Problem |Possible Fix|
|-------|------------------|------------|
|My WeatherSat CR03 has a Green LED light| Your WeatherSat thinks it's a Ground Station| Ensure that the CW01 is NOT connected. The WeatherSat should have a Blue LED. It will flash if it is sending data.|
|My ground station CR03 has a Blue LED light | Your Ground Station thinks it's a WeatherSat | Ensure that the CW01 is connected. The ground station should have a Green LED |
|My CR03 has a Red LED light| Your CR03 is deciding if it should be a WeatherSat or Ground Station| Nothing, just wait|
|When I hit 'upload' on the xLoader tool nothing happens| Switches are not in 'A and DCE' configuration | Flip the switches to the appropriate location|
|-|Connection has become disrupted. This is indicated by no LED light.| Unplug and plug it back in. Try uploading again|
|-| You have a CW01 xChip connected| Remove the CW01 xChip so that you only have a CR03 and IP01 xChip|

# View Debugging Information

It is possible to view limited debugging information using the Arduino IDE Serial Monitor
