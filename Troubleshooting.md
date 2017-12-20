# Standard Troubleshooting Steps

Please direct all issues to the Space Data Dashboard forums, and check for solutions there as well if you do not see your issue below. If you solve a problem and do not see it documented, please post something on the forums as well so that we can build a large set of resources.

For troubleshooting the programming tutorials go [here](code-labs\code-Troubleshooting)

***

When you communicate issues to the ThinSat program, these are the generic steps we will have you perform.

1. Check that your XinaBox Kits are assembled correctly
  1. The Engineering model has all sensors, a CW01, and does not have a CR03 (radio module)
  2. The  [Ground Station](build-your-ground-station) has a CW01 and a CR03
  3. The [WeatherSat](build-your-weathersat) does NOT have a CW01, and you must have all sensors attached.
2. [Reflash your CW01](flashtool)
  3. Test that data is getting to the dashboard.
1. [Rerun xLoader on your CR03 xChips](xloader)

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
| I can't flash| Switches are in the wrong position | Put switches in B and DCE position |  ![](tutorial-images/flashtool-fix-switch-live.gif)|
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

### Radio module

|Symptom| Possible Problem |Possible Fix| Steps to Remedy |
|-------|------------------|------------|-----------------|
| | | | | |
