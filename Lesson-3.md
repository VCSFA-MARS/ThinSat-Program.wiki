# Your First Program: Output!

One of the most important things a program can do is tell you something. It can be an answer to a math problem, a measurement, a search result, or anything, really. On a computer, output is usually displaying something on a screen like text or graphics.

Text is the most basic kind of output most programs can generate. Arduinos don't have a lot of options for text output since they don't have built in screen, but they can send text over the USB connection to the computer they're connected to. So that's where we will start.

## Interacting with Your Arduino Over USB

1. Open the Serial Monitor in the Arduino IDE, by clicking on the magnifying glass in the upper right corner.

![serial monitor button](serial-monitor-button.png)

The Serial Monitor display will pop up.

![Image of an empty Serial Window](serial-window.png)

   You will notice some settings on the bottom of the window:

  * "No Line Ending" (or "Newline" on a Mac)
  * 9600 baud
  * Autoscroll on.

These are the default values, and they tell the Serial Monitor how to interpret the data coming over USB from the Arduino. We will cover some of this in
[Deeper Understanding](#deeper-understanding), but for now just know that the defaults are good.

The large empty white area is the input area, and it is empty because the board isn't sending any data. Let's fix that!

## Write Your First Code!

1. Add the following line of code to the `void setup()` function between the `{ }` : `Serial.begin(9600);`
2. Add the following line of code to the `void loop()` function between the `{ }` : `Serial.print("Hello World!");`

> NOTE: Remember the syntax rules from lesson 1.

  Your entire code should look like this:

  ```Arduino
  void setup() {
  // put your setup code here, to run once:
  Serial.begin(9600);
}

void loop() {
  // put your main code here, to run repeatedly:
Serial.print("Hello World");

}
  ```

  What do these instructions do?
* `Serial.begin(9600);`
  -  `Serial.begin` is the command that initializes the serial connection. It tells the Arduino that we are going to use the serial monitor and that the program will send information back and forth.
  -  This command is in `void setup()` because we only need to do this step once.

* `Serial.print("Hello World");`
  - `Serial.print` is the command that says we are going to 'print' information onto the Serial Monitor.
  - The syntax of the command `(" ")` tells the program what to print. Whatever is in the `(" ")` will be printed.


  > Helpful Hint: You can think of this like reading a sentence where someone is speaking:
  >
  > Emily said "Hello World!".
  >
  > You know what Emily said because it is in quotation marks.

----

 Now it's time to get your program onto the Arduino:

1. Verify the program by clicking the check-mark button. You will need to save the sketch when the pop up appears.

If everything worked, you will see some text at the bottom of the Arduino IDE that looks something like this:

```
Sketch uses 1308 bytes (4%) of program storage space. Maximum is 32256 bytes.
Global variables use 190 bytes (9%) of dynamic memory, leaving 1858 bytes for local variables. Maximum is 2048 bytes.
```

3. Check your program carefully if you have an error message and fix it by making it match the [code from step 1](#write-a-message-to-the-computer-from-the-arduino), and reverify.

Error messages, also called compiler errors, are common and easily fixable. Below is an example of an error message:

```
exit status 1
missing terminating " character
```

Error messages mean the computer doesn't know how to interpret what you wrote and is unable to send the program to the Arduino.

In the example above, I forgot to close the `"` marks in my `Serial.print()` statement. The Arduino IDE will try to highlight the problem line for you in red. Sometimes errors can be tricky to find, and the messages can be a lot more cryptic.

> TRY IT: Try making intentional typos and seeing what the error messages look like, then fix them.

4. Upload the program once it verifies without error by clicking the ➜ button.

When the upload completes, the Arduino will reboot and start running your program - let's check out what the Arduino is saying!

# Running Our First Program

>REVIEW: Since `Serial.print("Hello World")` command is in `void loop()`, what do you expect to see?

How do your expectations compare to what was actually printed?

## Modifying Our First Program

Our first code was pretty cool, but maybe we want to clean up the output. Let's see if we can modify it to make it better.

1. Add `Serial.println();` after `Serial.print("Hello World");`

You should now have a program that looks like this:


``` Arduino
void setup() {
  // put your setup code here, to run once:
  Serial.begin(9600);
}

void loop() {
  // put your main code here, to run repeatedly:
  Serial.print("Hello World!");
  Serial.println();
}
```

2. Verify and upload the program to your Arduino, correcting any errors if you have them.

What is different from your first code? What do you think `Serial.println();` does?

Answer: `Serial.println()` Makes the serial print to a new line, like pressing the `enter` key on your keyboard.

> TRY IT: Try modifying  `Serial.print("Hello World!");` to print your name on the screen!

>TRY IT: What happens if you put text inside `Serial.println()`? Don't forget to use quotation marks.



Let's make another modification.

3. Add `delay(1000);` after `Serial.println();` .

You should now have a program that looks like this:

```Arduino
void setup() {
  // put your setup code here, to run once:
  Serial.begin(9600);
}

void loop() {
  // put your main code here, to run repeatedly:
  Serial.print("Hello World!");
  Serial.println();
  delay(1000);
}
```

4. Verify and upload the program to your Arduino, correcting any errors if you have them.

What is different from your first code? What do you think `delay(1000);` does?

Answer: `delay()` Is a command that makes your Arduino pause. The number inside the parentheses is the number of milli-seconds it will wait, so `delay(1000)` will pause the Arduino for one second.

> TRY IT: Try modifying the `delay(1000)` number to a bigger or smaller value.


## Important Lesson!

We are going to do a final experiment.

1. Comment out the `Serial.begin(9600);` line, by inserting `//` in front of the line. This will make the compiler ignore the line, effectively removing it.

You should now have a program that looks like this:

```Arduino
void setup() {
  // put your setup code here, to run once:
  // Serial.begin(9600);
}

void loop() {
  // put your main code here, to run repeatedly:
  Serial.print("Hello!");
  Serial.println();
  delay(1000);
}
```

2. Verify and upload the code to your Arduino.

The serial monitor is no longer being initialized in the `void setup()` function, and you can no longer print to the monitor.

**Just because it compiles and uploads, doesn't mean it works without error!**

Computers can only do what we tell them. They let us make mistakes as long as our mistakes follow the rules of the language and syntax. If you ask it to do something that doesn't make sense, but you ask it correctly, it'll do something that doesn't make sense.



# Deeper Understanding

## Using Arduino's Built-in Commands

Arduino has a lot of instructions pre-made for you to use. They are organized into collections called Libraries. A library generally has some kind of theme - it's like a toolkit for solving certain kinds of problems. In this case, we are using the `Serial` library, which is Arduino's built-in library to handle sending messages over USB to the Serial Monitor.

`Serial` has [many useful functions](https://www.arduino.cc/en/Reference/Serial), but we will just use `begin()` and `print()` for now.

To call the `begin()` function from the `Serial` library, we use some programming syntax called "dot notation." First you write the name of the library, and then you add the name of the function you want using a `.` to join them like this:

```Arduino
Library.function(argument)
```

It might seem backwards at first because you are putting the name of the recipient before the message. I like to think of it as Yoda speak.

> "Serial, begin a session you will"



## Baud Rate

Notice the number we passed as the argument to `Serial.begin()`. Does that number look familiar? Have we seen it somewhere earlier?

You got it, it’s the baud rate from the Serial Window! The command `Serial.begin(9600)`, tells the Arduino how fast to send the data, and the serial monitor setting is set to the same number so that it can receive data at the same rate.

A baud rate is bits per second, how much data is traveling through the USB per second. The default rate of 9600 is great for most projects.



Let's learn about formatting our serial output and asking for input through the serial window in [the next lesson](lesson-4).
