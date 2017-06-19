serial Monitor

upload code in B DCE mode

Unplug

flick switch to A DCE mode

plug back in

open Serial monitor

program starts after 10 seconds



***
The chip runs whatever program is loaded when it is plugged into the USB slot.

Programming opens the serial connection in the background, automatically

The IDE opens a serial connection and sends the program.
When the program has been received, the serial connection closes and the chip reboots.

After the reboot, the chip runs the new setup()


To keep from disconnecting the xChips, we can leverage this behavior:

With the chip in programming mode (Switch B) open a serial window. This makes the chip think it's in programming mode. Close the serial window to trigger an xChip reboot.

***
Program in B

switch to A.

OPen serial

Send any message

 
