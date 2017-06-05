# What is Arduino?

This is Arduino. 

![This is Arduino](arduino-uno-r3.png)

Ok, that's not very helpful.

Arduino is a combination of hardware and software for building custom electronic devices. They include a programmable chip (processor) that allows you to write your own program logic to generate any behavior you can imagine.

People use them to make everything from home automation systems, to robots and everything in-between.

Pretty neat, right?

Here is a brief description of the Arduino Ecosystem:

## System / Ecosystem
* **Hardware:** Atmel Processor (the chip)

  Your program actually runs on the Atmel processor on your Arduino board. If that doesn't mean anything to you, don't worry, it'll become clear in the next lesson.

* **Development Environment:** The Arduino IDE software

  This is where you write the code and actually program the chip. It makes a lot of the programming language tasks a lot easier. Speaking of the language:

* **Language:** 

  The language is a "C++" variant for embedded processors. Sounds fancy, right? Don't let it intimidate you - we'll be up and running in no time.

## What can you do with Arduino?

BY connecting electronic components (lights, switches, motors, sensors, etc...) to the different pins on the Arduino's processor you can build almost any electronic gadget you can imagine. Here are some of the things you can make the Arduino do to its input/output pins:

Fully configurable input/output pins
* Read voltage
* Read switch (by voltage)
* Send voltage
* Pulse-width modulation
* Read/Send data (over serial bus)
  * Means of communicating, controlling, etc with digital signals instead of having to make your own system using variable voltages.
  * Serial Busses available on Arduino:

``` 
  USB     universal serial bus
  UART    universal Asynchronous Receiver/Transmitter
  SPI     Serial Peripheral Interface
  I2C     Inter-Integrated Circuit
```
				
I2C is what the ThinSat program's x-Chips use. More about that later.
				
By combining these abilities with some program logic you can make all kinds of useful behaviors and gadgets.

Was any of that confusing? Don't worry if it is. We are going to work through examples that will clear all of this up.

Say this fast: She brews a proper cup of coffee in a copper coffee pot.

## Next steps

Now that we know a little more about what Arduino is, let's [get started](intro-lesson-part-1)!
