
## Lesson Goals:

By the end of this lesson, we should be able to write a basic Arduino program, send it to the Arduino, and run it. This lesson will cover the following topics:

1. Getting the Arduino IDE set up and talking to the board/chip (half the battle!)
2. Getting the IDE to send a program to the board/chip.
3. Understand the basic program structure
4. Our first (second) program! Output	- Writing text to the serial console
5. Variables - What they are, how they work, what you can do with them.
6. Input	- Reading text from the serial console
7. Basic logic: if/then statements
			
Let's get started!

# Getting Arduino IDE Installed and Setup

First some terminology: IDE stands for "Integrated Development Environment"

This just means a piece of software that lets your write programs, debug, compile, upload, and test them. These tasks could all be completed with a text editor and a few other programs, but it's much easier to do in the IDE because everything is in one place. We will go over compiling and debugging later. 

Let's get the Arduino IDE up and running.

## Installing the Arduino IDE
1. Download and install from [Arduino.cc](https://www.arduino.cc/en/Main/Software)
2. Follow the installer prompts. 
	
	It may ask you for permission to install some drivers. Yes 
3. Launch Arduino after install.

	You will see a programming window with an empty program template. This is the basic required structure of the Arduino language
	
	![Arduino IDE with a new program in the editor window](new-program-window.png)
	
	If you have already used the Arduino IDE, your window may have different text. Arduino IDE starts up with the last program file open when you launch the program. To follow along, just go to `File -> New` and it will open an editor window like the one above.
	
## The nickel tour

The main features we will be using have toolbar buttons on the IDE.

* **Verify** - This button will check our program for errors and make ut ready to be uploaded to the Arduino.
* **Upload** - This will upload your program to the Arduino. Once the upload is completed, the Arduino will reset and start running your code! 
* **Serial Monitor** - Allows you to interact with your arduino from your computer over a USB cable.
* **Editor Area** - Where you write your code
* **Message Area** - Error messages and success messages from program verification and uploading are displayed here.

![](arduino-ide-layout.png)


			
## Configure the Arduino IDE
1. Plug in the Arduino to USB

	Windows machines will probaly show a popup indicating that a driver is being installed and eventually that an Arduino Uno is ready to use on a particular Com port.
	
2. Select the port the Arduino is connected to by clicking the `Tools` menu and selecting `Port` (the default).
	This will bring up a list of available connections. 
	* Windows users are looking for something like `COM30 (Arduino/Genuino Uno)`
	* Mac users should have something like `/dev/cu.usbmodem1411411`

	Click the port, and now your Arduino IDE knows where to look for your board. That's a great start. Now we need to tell it what kind of board it's going to see.
	
3. Select the board we are working with by clicking: `Tools` then `Board`

	Again this will bring up a list, except this time it's a list of all the different Arduino boards the IDE supports. In our case we want `Arduino/Genuino Uno`
		
> 	NOTE: We are starting with the Arduino boards, so we won't set up the custom board that the x-chips use this time. - But we will go through that process later so we get the experience setting one up.

Awesome, we're making good progress. A lot of the problems you are likely to have when you are first starting out come from the configuration of the Arduino IDE. They have done a lot of work to make it as easy as possible, but it can still trip you up. If the port and board aren't correctly chosen, you won't be able to send your program to your Arduino, and that's no fun.

Let's get to some of that fun stuff now.

## Sending a program to your Arduino

It's board programming time. Make sure you have a window up with a new program open (like the picture in [Installing the Arduino IDE](#installing-the-arduino-ide)

1. Upload your first program to the Arduino by clicking the upload button.

	This will:
	
	1. Verify (compile - I promise we'll talk about this later) the program
	2. Put the board into programming mode
	3. Send the new program
	4. Reboot the Arduino after the program is uploaded.
			
	Hopefully you didn't have any issues. The most common problems are:
			
	* Wrong board selected
	* Wrong port selected
	* Old/bad drivers for the board. 
		* This is unlikely for us this time, since we're using standard Arduino chips. When we start using the x-chips, we may run into this but we'll deal with drivers then.
		* Some windows machines might need updated - use device manager and update. There are drivers in the Arduino/drivers directory (.inf)


2. Celebrate!  
	
	If we made it this far, the game is already over and it's all downhill from here. There are tons of great programming resources online, and now we have the tools to connect to our Arduinos, send it our programs and do some testing. 
	
	You could learn Arduino programming completely on your own with just these basic skills, trial and error, and a little patience. Don't worry, we won't be throwing you in the deep end. Let's go over how a program works in the [next section](Intro Lesson---part-2.md).

		
		
		