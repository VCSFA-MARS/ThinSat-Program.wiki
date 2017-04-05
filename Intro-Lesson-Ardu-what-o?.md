# What is Arduino?

![](arduino-uno-r3.png)

## System / Ecosystem
* Hardware - Chip (Atmel)
* Development Environment - Writes code and actually programs the chip
* Language - "C" - with some ease of use simplifications

## What can you do with Arduino?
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
				
I^2C is what the xChips use. More about that later.
				
By combining these abilities with some program logic you can make all kinds of useful behaviors and gadgets.

## Next steps

Now that we know a little more about what Arduino is, let's [get started](intro-lesson-part-1)!
