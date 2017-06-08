# Lab 1: Hello World!

To perform this lab you will need:
1. IP01 xChip- USB module
2. CW01 xChip- WiFi module and processor
3. OD01 xChip- OLED display module
4. 2 connector pieces

***

Let's put together our firs xSystem!

Take IP01 (the USB module), CW01 (the processor module), and the Display module and click them together using the connectors. It should look something like this:

![x-chip test assembly](xinabox-images/first-xchip-test.jpg)

Plug it into your USB port. Make sure to select the correct port from `Tools > Port`

Now open an example file from one of the libraries we just installed. Let's test the Display module by going to `File > Examples > xOD01 > OD01_HelloWorld`

A program will load in your Arduino IDE. Click the upload button. If everything worked, you'll see something like this:

![](xinabox-images/xchip-hello-world-upload.png)



Notice the upload progress. Once it's done, your x-chips should reboot and display the following:

![](xinabox-images/first-xchip-running.jpg)

You did it!

Now that we have everything working, we'll start learning about each x-chip module and how to use it.
