
## Lesson Goals:

By the end of this lesson, we should be able to write a basic Arduino program, send it to the Arduino, and run it. This lesson will cover the following topics:

1. Get the Arduino IDE installed, set up and talking to the board (half the battle!).
2. Get the IDE to send a program to the board.
3. Understanding the basic program structure.
4. Our first program! Output-- Writing text to the serial console.
5. Variables -- What they are, how they work, what you can do with them.
6. Input -- Reading user input text from the serial console.
7. Basic logic -- if/then statements.

Let's get started!

# Getting Arduino IDE Installed and Setup

First some terminology: IDE stands for "Integrated Development Environment".

This just means a piece of software that lets you write programs and debug, compile, upload, and test them. These tasks could all be completed with a text editor and a few other programs, but it's much easier to do in the IDE because everything is in one place.

Let's get the Arduino IDE up and running.

## Installing the Arduino IDE

1. Download and install from [Arduino.cc](https://www.arduino.cc/en/Main/Software)
2. Follow the installer prompts. It may ask you for permission to install some drivers. Select 'Yes'.
3. Launch Arduino after install.

  You will see a programming window with an empty program template. This is the basic required structure of the Arduino language.

  ![Arduino IDE with a new program in the editor window](new-program-window.png)

  If you have already used the Arduino IDE, your window may have different text. Arduino IDE starts up with the last program file open when you launch the program. To follow along, just go to `File -> New` and it will open an editor window like the one above.

## The Nickel Tour

The main features we will be using have toolbar buttons on the IDE.

* **Verify** - This button will check our program for errors and make it ready to be uploaded to the Arduino.
* **Upload** - This will upload your program to the Arduino. Once the upload is completed, the Arduino will reset and automatically start running your code!
* **Serial Monitor** - Allows you to interact with your Arduino from your computer over a USB cable.
* **Program Editor Area** - Where you write your code.
* **Arduino Message Area** - Error messages and success messages from program verification and uploading are displayed here.

![](arduino-ide-layout.png)

## Configuring the Arduino IDE
1. Plug in the Arduino into the USB port using the supplied cable. Windows machines will probably show a popup indicating that a driver is being installed and eventually that an Arduino Uno is ready to use.

2. Select the port the Arduino is connected to by clicking the `Tools` menu and selecting `Port` (the default).
  This will bring up a list of available connections.
    * Windows users are looking for something like `COM30 (Arduino/Genuino Uno)`
    * Mac users should have something like `/dev/cu.usbmodem1411411`

  Click the port, and now your Arduino IDE knows which USB port to look for your board. That's a great start. Now we need to tell it what kind of board it's going to see.

  > NOTE: If you plug your Arduino into a different USB Port, the IDE may not know where your Arduino is anymore and you will have to redo this step.

3. Select the board we are working with by clicking: `Tools` then `Board`

  This will bring up  a list of all the different Arduino boards the IDE supports. In our case, we want `Arduino/Genuino Uno`
  ​
  > NOTE: We are starting with the Arduino boards, so we won't set up the custom board that the xChips use this time.

Awesome! We're making good progress. A lot of the problems you are likely to have when you are first starting out come from the configuration of the Arduino IDE. The developers have done a lot of work to make it as easy as possible, but it can still be tricky. If the port and board aren't correctly chosen, you won't be able to send your program to your Arduino, and that's no fun.

Let's get to some of that fun stuff now.

## Sending a program to your Arduino

It's programming time. Open a new window up with a new blank program, shown below.

  ![Arduino IDE with a new program in the editor window](new-program-window.png)

1. Upload this program to the Arduino by clicking the upload button. The IDE will:

  * Verify and compile the program.
  * Put the board into programming mode.
  * Send the new program.
  * Reboot the Arduino after the program is uploaded.
     ​

  Hopefully you didn't have any issues, but if you did, the most common problems are:
  ​		
  * Wrong board selected
  * Wrong port selected
  * Old/bad drivers for the board
    * This is unlikely for us this time, since we're using standard Arduino chips. When we start using the xChips, we may run into this.
    * Some Windows machines might need to be updated - use device manager and update. There are drivers in the Arduino/drivers directory (.inf).


2. Celebrate!  

  There are tons of great programming resources online, and now we have the tools to connect to our Arduinos, send our programs and do some testing.

  Let's go over how a program works in the [next section](intro-lesson-part-2).

  ​

## Lesson Goals:

By the end of this lesson, we should be able to write a basic Arduino program, send it to the Arduino, and run it. This lesson will cover the following topics:

1. Get the Arduino IDE installed, set up and talking to the board (half the battle!)
2. Get the IDE to send a program to the board.
3. Understand the basic program structure
4. Our first program! Output- Writing text to the serial console
5. Variables - What they are, how they work, what you can do with them.
6. Input- Reading user input text from the serial console
7. Basic logic: if/then statements
   ​		
Let's get started!

# Getting Arduino IDE Installed and Setup

First some terminology: IDE stands for "Integrated Development Environment"

This just means a piece of software that lets your write programs, debug, compile, upload, and test them. These tasks could all be completed with a text editor and a few other programs, but it's much easier to do in the IDE because everything is in one place.

Let's get the Arduino IDE up and running.

## Installing the Arduino IDE
1. Download and install from [Arduino.cc](https://www.arduino.cc/en/Main/Software)
2. Follow the installer prompts.

  It may ask you for permission to install some drivers. Select Yes
3. Launch Arduino after install.

  You will see a programming window with an empty program template. This is the basic required structure of the Arduino language

  ![Arduino IDE with a new program in the editor window](new-program-window.png)

  If you have already used the Arduino IDE, your window may have different text. Arduino IDE starts up with the last program file open when you launch the program. To follow along, just go to `File -> New` and it will open an editor window like the one above.

## The nickel tour

The main features we will be using have toolbar buttons on the IDE.

* **Verify** - This button will check our program for errors and make ut ready to be uploaded to the Arduino.
* **Upload** - This will upload your program to the Arduino. Once the upload is completed, the Arduino will reset and automatically start running your code!
* **Serial Monitor** - Allows you to interact with your arduino from your computer over a USB cable.
* **Program Editor Area** - Where you write your code
* **Arduino Message Area** - Error messages and success messages from program verification and uploading are displayed here.

![](arduino-ide-layout.png)

## Configure the Arduino IDE
1. Plug in the Arduino into the USB port using the supplied cable.

  Windows machines will probably show a popup indicating that a driver is being installed and eventually that an Arduino Uno is ready to use.

2. Select the port the Arduino is connected to by clicking the `Tools` menu and selecting `Port` (the default).
  This will bring up a list of available connections.
  * Windows users are looking for something like `COM30 (Arduino/Genuino Uno)`
  * Mac users should have something like `/dev/cu.usbmodem1411411`

  Click the port, and now your Arduino IDE knows which USB port to look for your board. That's a great start. Now we need to tell it what kind of board it's going to see.

  > NOTE: If you plug your Arduino into a different USB Port, the IDE may not know where your Arduino is anymore and you will have to redo this step.

3. Select the board we are working with by clicking: `Tools` then `Board`

  This will bring up  a list of all the different Arduino boards the IDE supports. In our case we want `Arduino/Genuino Uno`
  ​
  > NOTE: We are starting with the Arduino boards, so we won't set up the custom board that the xChips use this time.

Awesome, we're making good progress. A lot of the problems you are likely to have when you are first starting out come from the configuration of the Arduino IDE. The developers have done a lot of work to make it as easy as possible, but it can still be tricky. If the port and board aren't correctly chosen, you won't be able to send your program to your Arduino, and that's no fun.

Let's get to some of that fun stuff now.

## Sending a program to your Arduino

It's programming time. Open a new window up with a new blank program, shown below.

  ![Arduino IDE with a new program in the editor window](new-program-window.png)

1. Upload this program to the Arduino by clicking the upload button.

  The IDE will:

  1. Verify and compile the program
  2. Put the board into programming mode
  3. Send the new program
  4. Reboot the Arduino after the program is uploaded.
     ​
  Hopefully you didn't have any issues but if you did the most common problems are:
  ​		
  * Wrong board selected
  * Wrong port selected
  * Old/bad drivers for the board.
    * This is unlikely for us this time, since we're using standard Arduino chips. When we start using the xChips, we may run into this.
    * Some Windows machines might need updated - use device manager and update. There are drivers in the Arduino/drivers directory (.inf)


2. Celebrate!  

  There are tons of great programming resources online, and now we have the tools to connect to our Arduinos, send our programs and do some testing.

  Let's go over how a program works in the [next section](intro-lesson-part-2).

  ​

## Lesson Goals:

By the end of this lesson, we should be able to write a basic Arduino program, send it to the Arduino, and run it. This lesson will cover the following topics:

1. Get the Arduino IDE installed, set up and talking to the board (half the battle!)
2. Get the IDE to send a program to the board.
3. Understand the basic program structure
4. Our first program! Output- Writing text to the serial console
5. Variables - What they are, how they work, what you can do with them.
6. Input- Reading user input text from the serial console
7. Basic logic: if/then statements
   ​		
Let's get started!

# Getting Arduino IDE Installed and Setup

First some terminology: IDE stands for "Integrated Development Environment", It is also called a compiler.

This just means a piece of software that lets your write programs, debug, compile, upload, and test them. These tasks could all be completed with a text editor and a few other programs, but it's much easier to do in the IDE because everything is in one place.

Let's get the Arduino IDE up and running.

## Installing the Arduino IDE
1. Download and install from [Arduino.cc](https://www.arduino.cc/en/Main/Software)
2. Follow the installer prompts.

  It may ask you for permission to install some drivers. Select Yes
3. Launch Arduino after install.

  You will see a programming window with an empty program template. This is the basic required structure of the Arduino language

  ![Arduino IDE with a new program in the editor window](new-program-window.png)

  If you have already used the Arduino IDE, your window may have different text. Arduino IDE starts up with the last program file open when you launch the program. To follow along, just go to `File -> New` and it will open an editor window like the one above.

## The nickel tour

The main features we will be using have toolbar buttons on the IDE.

* **Verify** - This button will check our program for errors and make ut ready to be uploaded to the Arduino.
* **Upload** - This will upload your program to the Arduino. Once the upload is completed, the Arduino will reset and automatically start running your code!
* **Serial Monitor** - Allows you to interact with your arduino from your computer over a USB cable.
* **Program Editor Area** - Where you write your code
* **Arduino Message Area** - Error messages and success messages from program verification and uploading are displayed here.

![](arduino-ide-layout.png)

## Configure the Arduino IDE
1. Plug in the Arduino into the USB port using the supplied cable.

  Windows machines will probably show a popup indicating that a driver is being installed and eventually that an Arduino Uno is ready to use.

2. Select the port the Arduino is connected to by clicking the `Tools` menu and selecting `Port` (the default).
  This will bring up a list of available connections.
  * Windows users are looking for something like `COM30 (Arduino/Genuino Uno)`
  * Mac users should have something like `/dev/cu.usbmodem1411411`

  Click the port, and now your Arduino IDE knows which USB port to look for your board. That's a great start. Now we need to tell it what kind of board it's going to see.

  > NOTE: If you plug your Arduino into a different USB Port, the IDE may not know where your Arduino is anymore and you will have to redo this step.

3. Select the board we are working with by clicking: `Tools` then `Board`

  This will bring up  a list of all the different Arduino boards the IDE supports. In our case we want `Arduino/Genuino Uno`
  ​
  > NOTE: We are starting with the Arduino boards, so we won't set up the custom board that the xChips use this time.

Awesome, we're making good progress. A lot of the problems you are likely to have when you are first starting out come from the configuration of the Arduino IDE. The developers have done a lot of work to make it as easy as possible, but it can still be tricky. If the port and board aren't correctly chosen, you won't be able to send your program to your Arduino, and that's no fun.

Let's get to some of that fun stuff now.

## Sending a program to your Arduino

It's programming time. Open a new window up with a new blank program, shown below.

  ![Arduino IDE with a new program in the editor window](new-program-window.png)

1. Upload this program to the Arduino by clicking the upload button.

  The IDE will:

  1. Verify and compile the program
  2. Put the board into programming mode
  3. Send the new program
  4. Reboot the Arduino after the program is uploaded.
     ​
  Hopefully you didn't have any issues but if you did the most common problems are:
  ​		
  * Wrong board selected
  * Wrong port selected
  * Old/bad drivers for the board.
    * This is unlikely for us this time, since we're using standard Arduino chips. When we start using the xChips, we may run into this.
    * Some Windows machines might need updated - use device manager and update. There are drivers in the Arduino/drivers directory (.inf)


2. Celebrate!  

  There are tons of great programming resources online, and now we have the tools to connect to our Arduinos, send our programs and do some testing.

  Let's go over how a program works in the [next section](intro-lesson-part-2).

  ​
