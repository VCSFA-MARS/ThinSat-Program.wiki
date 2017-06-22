# Lab 0: Blink!

To perform this lab you will need:
1. IP01 xChip- USB module
2. CW01 xChip- WiFi module and processor
3. 1 connector piece

***

## Introduction

Welcome to the xChips Labs! In these labs you will learn the basics of Arduino programming, how to connect and use all the xChips in an xSystem, and a deeper understanding of the underlying science behind everything we've done. Afterwards, we will begin the integration of the xSystem with ThinSats to so that we can accomplish our ultimate mission of conducting science experiments in outer space.

In Lab 0, we will introduce the fundamental xChip configuration and a simple piece of code to demonstrate the interaction between our software and hardware.


## Assembly
Every xSystem will require the IP01, which connects the xSystem to our computer, and the CW01, which contains the microcontroller and WiFi for the whole xSystem.

Take the IP01 and CW01 and click them together using the connectors.

  > **NOTE:** Your IP01 USB module has two switches. Be sure they are set to "B" and "DCE." Some versions of the module will have the switches on the back side of the chip. We will learn more about this later.

It should look something like this:

![lab 0 assembly](tutorial-images/lab-0-setup.jpg)

Plug it into your USB port, which will power your circuit. The LEDs should flash momentarily while it boots up.

## Run the Code

In the Arduino IDE, replace everything in the sketch with the following code.

```
/////////////////////////////
// This lab blinks and changes colors on the CW01 xChip
// IP01, CW01 xChips used
// Written by E. Bujold
/////////////////////////////

#include <xCore.h>  // Needed to make CW01 xChip usable
// Define LED locations and variable names
// The LEDs are soldered in place and cannot be changed.
const int RED = 12;
const int GREEN = 13;
const int BLUE = 5;

void setup() {
// Define use of pins
  pinMode( RED,   OUTPUT);  
  pinMode( GREEN, OUTPUT);
  pinMode( BLUE,  OUTPUT);

}

void loop(){
// This function runs repeatedly
int DWELL = 500;  // Everywhere in the code that says DWELL will be replaced by this number.

int pin = GREEN;   // You can change this to RED, GREEN, or BLUE
  digitalWrite(pin, HIGH);  // Turn on
  delay(DWELL);             // Stay on for dwell time
  digitalWrite(pin, LOW);   // Turn off
  delay(DWELL);             // Stay off for dwell time


pin = BLUE;     // Redefine this pin a different color than the one above
  digitalWrite(pin, HIGH);  // Turn on
  delay(DWELL);             // Stay on for dwell time
  digitalWrite(pin, LOW);   // Turn off
  delay(DWELL);             // Stay off for dwell time

pin = RED;     // Redefine this pin a different color than the one above
  digitalWrite(pin, HIGH);  // Turn on
  delay(DWELL);             // Stay on for dwell time
  digitalWrite(pin, LOW);   // Turn off
  delay(DWELL);             // Stay off for dwell time

}
```
Don't worry about what all the code means. Press the Upload button to send the code to the xSystem. Once it has finished uploading, the CW01 should be flashing its LED green, blue, and red!

This simple lab shows us how we can command electronics using a software program. Check out the Deeper Understanding section below to get some important explanations behind what we are doing. Continue to [Lab 1](xchip-lab-1) to see how to build off of this basic xSystem.

## Deeper Understanding

### Hardware vs. Software

Hardware refers to all the physical pieces of our xSystem electronics, like the lights, connectors, processors, and switches. Many of the different hardware pieces are very small and interconnected inside the chips. The hardware works together

Software is the sketch that we write in the Arduino IDE. When we press the "Upload" button, our computer sends electronic signals to the xSystem processor, which then remembers new instructions and executes them using its connected hardware.

The fundamental connection between hardware and software here is that the Arduino IDE will convert our sketch into a series of signals that are sent over USB to the IP01 xChip, which then carries the message over to the processor in the CW01. The processor reconfigures its memory with the new program and runs it by sending new signals to different electronic components.

### Variables, Methods, and Functions

Variables, methods, and functions are three important elements of any code. A variable can be thought of as a box where a computer stores information. Variables are of different types and store characters and numbers of different storage sizes. An important part of writing our Arduino sketches is creating variables to store information. For example, we may create an `int` variable to store a value that a sensor reads and later display it to a screen.

Some common Arduino variable types are listed below:

* `char`
* `int`
* `long`
* `float`
* `byte`
* `double`

Variables are *initialized* before being used so the computer knows the new variable's name and type. They can then be set to a value or operated on. The example below demonstrates some uses of a variable.

```
float pressure;           //initialize "pressure"
float altitude=0;         //initialize "altitude"
pressure = 50.5;          //set value
altitude = altitude + 5;  //add 5 to previous value, save as new value
```

A method is a command that is performed either by itself or on an object. The Arduino IDE has many built-in methods and also contains many libraries for different pieces of hardware, each of which contain methods that the programmer can use. Methods will usually begin with a lowercase letter and be followed by a `()` that is either empty or filled with an input parameter. Methods can also return a value once complete. In this case, a method call can be used as a value for a variable. The example below clarifies some uses of methods.

```
Serial.print("Here are some methods.");   //use print method from Serial library
int uva = SW01.getUVA();                  //use value returned from SW01's getUVA() method to set "uva" variable
delay(1000);                              //use built-in Arduino method to delay the microcontroller for 1 second
```
A function is a chunk of code that returns a value (or `void`) and is defined so that it can be "called" anywhere in the code. In the [xChip Programming Basics](xChip-programming-basics) page, we learned that our Arduino programs will always have two functions called `void setup()` and `void loop()`. These are just two large standalone functions that directly affect the hardware microcontroller/processor. A programmer can write his own function and call on it anywhere in the rest of the code so that the function's instructions do not have to all be listed out each time. For example, defining a function called `myFunction()` that contains 5 lines of instructions will eliminate the need to write 5 lines every time the result of `myFunction()` is desired. When writing a function, it must be defined somewhere outside of `void setup()` and `void loop()`.
