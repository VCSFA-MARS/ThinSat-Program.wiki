# What is Arduino?

Arduino is an open-source electronics platform designed for beginners to get started with programming and electronics!

![This is Arduino](arduino-uno-r3.png)

Arduino is a combination of hardware and software for building custom electronic devices. They include a programmable chip (processor) that allows you to write your own programs to generate any behavior you can imagine.

People use them to make musical instruments, home automation systems, robots, run science experiments and everything in-between.

Pretty neat, right?

Here is a brief description of the Arduino Ecosystem:

## System / Ecosystem
* **Hardware:** Atmel Processor (the chip).

  Your program actually runs on the Atmel processor on your Arduino board. If that doesn't mean anything to you, don't worry. It will become clear in the next lesson.

* **Development Environment:** The Arduino IDE software.

  This is where you write the code on your computer and actually program the chip. It makes a lot of the programming language tasks a lot easier. Speaking of the language...

* **Language:** The Arduino language.

  The language is a "C++" variant for embedded processors. Sounds fancy, right? Don't let it intimidate you -- we'll be up and running in no time.

## What can you do with Arduino?

By connecting electronic components (lights, switches, motors, sensors, etc.) to the different pins on the Arduino's processor you can build almost any electronic gadget. Here are some of the things you can make the Arduino do to its input/output pins.

Fully configurable input/output pins:
* Read voltage
* Read switch (by voltage)
* Send voltage
* Pulse-width modulation
* Read/Send data (over serial bus)
  * Means of communicating, controlling, etc. with digital signals instead of having to make your own system using variable voltages.
  * Serial Buses available on Arduino:

```
  USB     Universal Serial Bus
  UART    Universal Asynchronous Receiver/Transmitter
  SPI     Serial Peripheral Interface
  I2C     Inter-Integrated Circuit
```

I2C is what the ThinSat program's xChips use. More about that later.

By combining these abilities with some program logic, you can make all kinds of useful behaviors and gadgets.

## Next steps

Now that we know a little more about what Arduino is, let's [get started](intro-lesson-part-1)!
