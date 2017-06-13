# Lab 2: Light Sensor

To perform this lab you will need:
1. IP01 xChip- USB module
2. CW01 xChip- WiFi module and processor
3. OD01 xChip- OLED display module
4. SL01 xChip- Visible light and UVA/UVB sensor
5. 3 connector pieces

***
## Assembly

Click your pieces together using the connector pieces. The xChips can be plugged together in any configuration, and the xSystem will work no matter which chips are attached to each other.

![Lab 2 Setup](C:\Users\MARS\Documents\Arduino-Lessons.wiki\tutorial-images\lab-2-setup.JPG)

## The SL01 xChip: LUX

What is lux? Lux is a unit of measurement, like a meter or an inch, and it is a way to determine visible light intensity.

The Sl01 visible light sensor can detect light from 3 lux to 220,000 lux.

> Direct sunlight is 120,000 lux!

Can you think of an application where a light sensor would be useful?

![SL01 Chip](C:\Users\MARS\Documents\Arduino-Lessons.wiki\xinabox-images\SL01.png)

Sensors like these are practical for automatic lighting applications, such as street lights that automatically turn on at night and your cell phone's 'auto-brightness' feature.

## Upload your code

Copy and paste the code from below into your Arduino IDE. Verify and upload the program onto your xSystem.

  > **NOTE:** Your IP01 USB module has two switches. Be sure they are set to "B" and "DCE." The xChip will not be able to receive code if it is in any other configuration.

```Arduino
//////////////////////////////////////////////
// This code reads LUX and displays the data on the OLED
/////////////////////////////////////////////

#include <xCore.h>  //This library makes the processor usable
#include <xSL01.h>  //This library makes the light sensor usable
#include <xOD01.h>  //This library makes the OLED screen usable

void setup() {
// These first commands prepare the xSystem, by starting the chips
// This section will run only once

Wire.begin(2,14); // Start the I2C Communication with xSystem
OLED.begin();     // Turn on the OLED display
SL01.begin();     // Start the  SL01 Sensor

OD01.set2X();     // Set the font size to large

OD01.println("===========");
OD01.println("XinaBox LUX");
OD01.println("===========");

delay(5000);    //delay before beginning loop function
}

void loop() {
// This is where the body of the program is
// This section will repeat indefinitely

OD01.clear();   // Clear the display
SL01.poll();    // Poll Sensor for collect data

OD01.println("Light Level: ");  
OD01.print(SL01.getLUX());      //Read information from sensor and print it
OD01.println(" LUX");

if (SL01.getLUX() < 150){       // If the lux level is less than 150
  OD01.println ("It's dark!");  // Then print this information
  }

delay(2000);                    // Two second delay before restarting the loop
}
```

You will see the "Title Screen" display for a few seconds and then the real-time light sensor levels will print to screen repeatedly.

***

## Logic Statements

**TRY IT:** Try varying the amount of light that the sensor receives by shadowing it or shining a light on it. How does this affect the display? 

Now gently cover the visible light sensor on the SL01 xChip with your finger. This will reduce the amount of light that reaches the sensor to nearly zero.

![It's Dark!](C:\Users\MARS\Documents\Arduino-Lessons.wiki\tutorial-images\its-dark.JPG)





# Deeper Understanding

The fact sheet for the sensor
[Link](http://media.digikey.com/pdf/Data%20Sheets/Austriamicrosystems%20PDFs/TSL4531.pdf)
