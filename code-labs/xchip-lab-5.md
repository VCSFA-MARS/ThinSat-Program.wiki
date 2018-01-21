# Lab 5: UVA and UVB

To perform this lab you will need:

1. IP01 xChip- USB module

2. CW01 xChip- WiFi module and processor

3. OD01 xChip- OLED display module

4. SL01 xChip- Visible light and UVA/UVB sensor

5. 3 Connector pieces

***

## Assembly

Click your pieces together using the connector pieces.

![Lab 5 Setup](code-labs/images/lab-2-setup.jpg)

### The Sun's Rays

The Sun emits a lot of energy in the form of heat, light and ultraviolet (UV) radiation. Our light sensor xChip, SL01, absorbs UVA/UVB light and converts it to an electric measurement.

## Detecting UVA/UVB with the SW01 xChip

In this code, you will need to connect to the serial monitor like we did in [Lab 4](xchip-lab-4), please review this lab for Serial Monitor troubleshooting. Once you are connected, you will be able to query the xSystem and get UV data!

Verify and upload the following code:

```Arduino
/////////////////////////////////////
// Send data from Serial Monitor to xSystem
// Uses SW01, CW01, OD01 and IP01 xChips
// Written by E. Bujold
/////////////////////////////////////

  #include <xCore.h>    //This library allows us to use the CW01 processor
  #include <xOD01.h>    //This library allows us to use the OD01 screen
  #include <xSW01.h>    //This library allows us to use the weather sensor
  #include <xSL01.h>    //This library makes the light sensor usable

void setup() {
  Wire.begin(2,14);     //Starts the xChips talking to each other
  Serial.begin(9600);   //Define serial monitor connection parameters
  OLED.begin();         //Turn on the OLED Screen
  SL01.begin();         //Turn on the light sensor

//These instructions will display on the OLED screen
//These instructions establish a serial monitor connection
  OD01.println("Flick the switch");
  OD01.println("from B to A");
  OD01.println();
  OD01.println("Open the Serial");
  OD01.println("Monitor and type 'go'");

while (!Serial.available()){
//Wait for serial monitor to be opened.
  delay(1000);
  }

//Type any message into the Serial Monitor to establish communication
  Serial.readString();

//This prints to the serial monitor   
  Serial.println("    Connection Established    ");
  Serial.println("~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~");
  Serial.println("       XinaBox Serial UV      ");
  Serial.println("~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~");

  delay (1000);   //Dramatic pause

  Serial.println("This program displays UV radiation measurements");
  Serial.println("Type 'a' for UVA, type 'b' for UVB");                 //Initial prompt
  Serial.println("~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~");    //Decorative divider

  OD01.clear();   //Clear OLED screen
  OD01.set2X();   //Set font size
}

void loop() {
//Get user input for the data they want.
//Display data to Serial Monitor
//Display text to OLED

  if (Serial.available() > 0) {   //If the serial monitor is open, do the following
    int text = Serial.read();     //Get text from user
    SL01.poll();                  //Read data from SL01 sensor

    switch(text){
    //Depending on input text, do one of the following
      case 'a':
        OD01.clear();
        OD01.print("    UVA");
        Serial.print("UVA Intensity: ");
        Serial.print(SL01.getUVA());
        Serial.println(" microWatts/cm^2");
        break;
      case 'b':
        OD01.clear();
        OD01.print("    UVB");
        Serial.print("UVB Intensity: ");
        Serial.print(SL01.getUVB());
        Serial.println(" microWatts/cm^2");
        break;
    }
  }
}

```

> **TRY IT:** Type `a` into the serial monitor and review the OLED and Serial Monitor display

> **TRY IT:** Type `b` into the serial monitor and review the OLED and Serial Monitor display

### Switch Statements

A `switch` statement is another type of conditional statement that allows you to choose between a few options easily. It differs from `if` statements because you can evaluate statements that are more complex than true/false.

The `break;` line tells the code to "break out" of the switch statement, or jump outside the `{ }`. This statement is used keep the other cases from being executed.

```
//Here is an example of how the logic works for a switch statement
//Compare it to the switch statement in our uploaded code

switch (variable){
  case '1':
    (if variable equals 1, do these things)
    break;
  case '2':
    (if variable equals 2, do these things)
    break;
  default:
    (if variable does not equal any other option, do this)
    break;
}
```


# Deeper Understanding

*UV Index*

It is not possible to accurately calculate UV Index with the XinaBox chips. You can make estimations but the light sensor does not differentiate between light intensities so you will never have a true calculation.

https://users.cs.jmu.edu/bernstdh/Web/CS159/pa1/Background_UltravioletIndex.pdf
