# Lab 1: Hello World!

To perform this lab you will need:
1. IP01 xChip- USB module
2. CW01 xChip- WiFi module and processor
3. OD01 xChip- OLED display module
4. 2 connector pieces

***

## Assembly
Let's put together our first xSystem!

Take IP01 (the USB module), CW01 (the processor module), and OD01 (the display module) and click them together using the connectors. It should look something like this:

![x-chip test assembly](xinabox-images/first-xchip-test.jpg)

Plug it into your USB port, and this will power your circuit, the LEDs should flash momentarily while it boots up. The processor is preinstalled with a Hello World program, so the display module should be display `Hello World` as well!

## Configuring the Arduino IDE
1. Open Arduino IDE.

2. Select the port the xChip is connected to by clicking the `Tools` menu and selecting `Port`.
  This will bring up a list of available connections.
    * Windows users are looking for something like `COM4`
    * Mac users should have something like `/dev/cu.usbmodem1411411`

  Click the port, and now your Arduino IDE knows which USB port to look for your xSystem. That's a great start. Now we need to tell it what kind of board it's going to see.

  > NOTE: If you plug your Arduino into a different USB Port, the IDE may not know where your xSystem is anymore and you will have to redo this step.


3. Select the board we are working with by clicking: `Tools` then `Board`

  This will bring up  a list of all the different Arduino boards the IDE supports. In our case, we want `Generic ESP8266`. Do not change any default settings.


## Our First Code

Copy this code into the Arduino IDE.

```Arduino
///////////////////////////////////////////////
//This program prints "Hello World" on xChip OD01
//////////////////////////////////////////////

#include "xCore.h"  //This library makes the processor usable
#include "xOD01.h"  //This library makes the OLED screen usable

void setup() {  
// These first commands prepare the xSystem, by starting the chips
// This section will run only once

Wire.begin(2,14); // Starts the communication with the xSystem
OLED.begin();     // Turn on the OLED Display OD01
}

void loop() {
// This is where the body of the program is.
// This section will repeat indefinitely

OD01.set1X();   // set display text to normal size

OD01.print("Hello World") ; // Display text on the OLED Screen

delay(2000);   // two second delay before executing the next command

OD01.clear();  // Sends a command to the OD01 to clear the display

//The program will now repeat from the top of void loop()
}
```

Next you will verify the code by pressing the blue arrow in the upper left corner of the Arduino IDE.

TROUBLESHOOTING

UPLOAD

Great! If everything worked out you should see this and every 2 seconds the worlds should flicker:
![PICTURE](no-link)

# Modifying Your Code

Let's see what else we can do with our program.



![](xinabox-images/first-xchip-running.jpg)

You did it!

Now that we have everything working, we'll start learning about each x-chip module and how to use it.
