# How to Install xChip Libraries

To use XinaBox, we need to install a library for xChip module. A library is a toolkit for programmers, that includes a set of premade commands to make programming easier and more functional. You only need to install libraries once.

The first library we will install is called xCore and it contains all the code that ties the xChip system together.

## Step 1

We will install the xCore library first. Download the library file by opening the xCore library link in the table below. The file `xCore-master.zip` will be saved to your computer.

For Mac users, your default Safari settings may cause downloaded .ZIP files to be automatically unzipped. In that case, your .ZIP file was moved to your Trash Can, and you will need to retrieve it.

| xChip | Name |Description          | Library |
|-------|------|---------------------|---------|
| <img src="xinabox-images/CW01.png" width="300" align="center"> |CW01  | WiFi module and processor. | [xCore](xinabox-libraries/xCore-master.zip)   |
| <img src="xinabox-images/OD01.png" width="300" align="center"> |OD01  | OLED display module.       | [xOD01](xinabox-libraries/xOD01-master.zip)   |
| <img src="xinabox-images/SW01.png" width="300" align="center"> |SW01  | Weather sensor module.     | [xSW01](xinabox-libraries/xSW01-master.zip)   |
| <img src="xinabox-images/SL01.png" width="300" align="center"> |SL01  | Light sensor module.       | [xSL01](xinabox-libraries/xSL01-master.zip)   |
| <img src="xinabox-images/IP01.png" width="300" align="center"> |IP01  | USB Interface Module.      | [None]    |


## Step 2

In the Arduino IDE, select `Sketch > Include Library > Add .ZIP Library...`

It will bring up a window that lets you browse your files. Browse to the location of your `xCore-master.zip` file. Select the file and click "Choose".

![](xinabox-images/arduino-add-library-zip.png)

Arduino will then import the library. To verify installation select `Sketch > Include Library` in the Arduino IDE toolbar and scroll to the bottom of the list. You should now see xCore listed.

Repeat for every xChip in the table.

## All Done!

 Next we'll put together some xChips and try out some code in [Lab 1](xchip-lab-1)!
