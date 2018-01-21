# Bonus Lab 0: Blue Fade!

To perform this lab you will need:
1. IP01 xChip- USB module
2. CW01 xChip- WiFi module and processor
3. 1 connector piece

***

## Assembly

Take the IP01 and CW01 and click them together using the connectors.

  > **NOTE:** Your IP01 USB module has two switches. Be sure they are set to "B" and "DCE."

![lab 0 assembly](code-labs/images/lab-0-setup.jpg)

## The Code

```Arduino
//////////////////////////////////////////////
// This code oscillates the blue LED.
// Uses  CW01, IP01 xChips
// Written by E. Bujold
/////////////////////////////////////////////

#include <xCore.h>  //This library makes the processor usable

// Only the blue LED is an analog connection
int BLUE = 5;

void setup() {
Wire.begin(2,14); // Start the I2C Communication with xSystem

pinMode( BLUE,  OUTPUT);
}

void loop() {

  for (int i = 0; i < 256; i++) {
  // Increase brightness from min to max
    analogWrite(BLUE, i);
    delay(5);
    if (i == 255){
    // When max brightness is reached:
       for (i; i > 0; i--) {
       // Decrease brightness from max to min
          analogWrite(BLUE, i);
          delay(5);
       }
     }
   }
 }
```
