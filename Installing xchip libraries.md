# Setting up Arduino IDE for x-chips - part 2

To use x-chips, we need the xCore library and a library for each special xchip module.

The first library we will install is called xCore and it contains all the code that ties the x-chip system together. We'll learn more about how the code works later. For now, let's get everything installed.

## Step 1

First we need the library file. You can download the xCore library at [this link](xinabox-libraries/xCore-master.zip). The file xCore-master.zip will be saved to your computer. Remember where you put it, because we're going to need it soon.

For Mac users, your default Safari settings may cause downloaded .ZIP files to be automatically unzipped. In that case, your .ZIP file was moved to your Trash Can.

In the Arduino IDE, select `Sketch > Include Library > Add .ZIP Library...`

It will bring up a window that lets you browse your files. Browse to the location of your [xCore-master.zip](xinabox-libraries/xCore-master.zip) file. Select the file and click "Choose".

![](xinabox-images/arduino-add-library-zip.png)

Arduino will import the library for you. select `Sketch > Include Library` and scroll to the bottom of the list. You should now see xCore listed. That means it worked!

## Step 2

Now we need to add the remaining libraries. It works exactly the same as above. Download the libraries for each chip from the table below. You already have CW01 installed, so you're ahead of the game!



| xChip | Description                | Library |
|-------|----------------------------|---------|
| <img src="xinabox-images/CW01.png" width="300" align="center">CW01  | WiFi module and processor. | [xCore](xinabox-libraries/xCore-master.zip)   |
| <img src="xinabox-images/OD01.png" width="300" align="center">OD01  | OLED display module.       | [xOD01](xinabox-libraries/xOD01-master.zip)   |
| <img src="xinabox-images/SW01.png" width="300" align="center">SW01  | Weather sensor module.     | [xSW01](xinabox-libraries/xSW01-master.zip)   |
| <img src="xinabox-images/IP01.png" width="300" align="center">SL01  | Light sensor module.       | [xSL01](xinabox-libraries/xSL01-master.zip)   |
| <img src="xinabox-images/IP01.png" width="300" align="center">IP01  | USB Interface Module.      | [None]    |
| <img src="xinabox-images/IP01.png" width="300" align="center"> IP01 | USB Interface Module.      | [None]    |


## Step 3

Let's test your library installation. First we need to put together some x-chips.

Take the USB module, the WiFi module, and the Display module and click them together using the connectors. It should look something like this:

![x-chip test assembly](xinabox-images/first-xchip-test.jpg)

Plug it into your USB port. Make sure to select the correct port from `Tools > Port`

Now open an example file from one of the libraries we just installed. Let's test the Display module by going to `File > Examples > xOD01 > OD01_HelloWorld`

A program will load in your Arduino IDE. Click the upload button. If everything worked, you'll see something like this:

![](xinabox-images/xchip-hello-world-upload.png)



Notice the upload progress. Once it's done, your x-chips should reboot and display the following:

![](xinabox-images/first-xchip-running.jpg)

You did it! 

Now that we have everything working, we'll start learning about each x-chip module and how to use it.
