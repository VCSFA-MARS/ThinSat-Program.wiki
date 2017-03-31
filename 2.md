# Part 1: Getting up and running with Arduino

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
2. Follow the installer prompts. It may ask you for permission to install some drivers. Yes 
3. Launch Arduino after install.
			You will see a programming window with a basic program template.
			This is the basic required structure of the Arduino language
			
## Configure the Arduino IDE
1. Plug in the Arduino to USB
			Should see a driver on windows - Arduino Uno with a message about what Com port.
2. Select the port the Arduino is connected to with `Tools -> Port: "COM1"` (the default).
			You should see something like `COM30 (Arduino/Genuino Uno)`
3. Select the board we are working with: `Tools -> Board Arduino/Genuino Uno`
		
			NOTE: We are starting with the Arduino boards, so we won't set up the custom 
			board that the x-chips use this time. - But we will go through that process
			later so we get the experience setting one up.
			
## Getting the IDE to send a program to the board/chip.

1. Upload your first program - Click the "->" button to upload. 

	This will verify (compile - I promise we'll talk about this later) the program, put the board into programming mode, send the new program, and reboot the Arduino after the program is uploaded.
			
	Hopefully no issues. The most common problems are:
			
	1. Wrong board selected
	2. Wrong port selected
	3. Old/bad drivers for the board. 
		* This is unlikely for us this time, since we're using standard Arduino chips. When we start using the x-chips, we may run into this but we'll deal with drivers then.
		* Some windows machines might need updated - use device manager and update. There are drivers in the Arduino/drivers directory (.inf)


2. Celebrate!  
	
	If we made it this far, the game is already over and it's all downhill from here. There are tons of great programming resources online, and now we have the tools to connect to our Arduinos, send it our programs and do some testing. 
	
	You could learn Arduino programming completely on your own with just these basic skills, trial and error, and a little patience. Don't worry, we won't be throwing you in the deep end. Let's go over how a program works.