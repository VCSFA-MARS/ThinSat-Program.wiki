# Intro Lessons - Part 2: Your first program!

Now that you have the Arduino IDE up and running, we will make our first program and upload it to the Arduino. 

## Understand the basic program building blocks

Arduino programs, which they call "sketches," are written in a variant of the C++ language. If that means something to you, then you probably have a good head start. If it doesn't mean anything to you, don't worry. We'll go over everything you need to know to get coding.

You can think of a program as a list of instructions for a computer to follow. There are some rules the computer follows as it reads, understands, and tries to follow those instructions.

### The (general/basic) Rules:

1. Top to bottom - mostly

	The computer will go line by line, from top to bottom, and follow each instruction. There are exceptions to this that we will learn about later, but in general your program instructions will be executed sequentially.
	
2. Spelling counts - Always!

	That includes capitalization. I know, I know, it's the worst. But the computer is pretty dumb, and it thinks we know exactly what we are doing. So if we misspell something, it thinks we must have meant it. What does this mean in practice?
	
	It means that `print` and `Print` would be two different instructions. If this sounds complicated, don't worry - the Arduino IDE has some tools built in that help you catch some of these problems. And once you've made the mistake once or twice, you'll know what happened and how to fix it.
	
3. Format matters - sort of

	Every language has a syntax. This just means a set of rules for how to write the instructions, and how the computer will understand them. It's kind of like punctuation and grammar for programming. There aren't a lot of rules, but you have to follow them or the computer will get *very* confused.
	
	We will cover the specifics later, but some examples are that every instruction ends with a `;` and that every `(` or `"` must have a corresponding `)` or `"`. If you forget, don't worry - the computer will let you know!
			
	
### Basic program elements and structure:

Let's take a look at the new program you [compiled and uploaded](##sending-a-program-to-your-arduino) in the last lesson.

![Arduino IDE with a new program in the editor window](new-program-window.png)
			
At the highest level, Arduino programs are made up of functions, which are like smaller programs inside your program (subroutines for my qBasic homies - represent!).
			
Every Arduino program (Arduino calls them sketches) must have these two functions: `setup()` and `loop()`
			
For now you just need to know that:
			
```Arduino
void setup() {
	// put your setup code here, to run once:
			
}
```
			
is the container for everything you want to happen when your Arduino first turns on, and

```Arduino
void loop() {
	// put your main code here, to run repeatedly:
			
}
```

is the container for the instructions that make your program execute your intent. We will worry later about what this `void` keyword does and functions and how a function is defined. Let's talk about how we use them.

Any instructions we put inside the `{ }` will be executed when the board powers up. After `setup()` the board will jump right to `loop()`. It will run all the instructions in the `loop()` curly braces and then when it's done, it will go back to the beginning of `loop()`.
	
### Comments

You probably noticed the `//` inside the `{ }`. Any text following `//` is ignored by the program. This is how you can write notes for clarity, or temporarily remove a line without erasing it. This is really useful when you're writing a program and want to try different approaches.
	
> **POP QUIZ!** Now that we've been over the basic program structure, can you figure out what your Arduino board is doing right now?
>  
> Hints:
>  
> * What do the lines in the `setup()` function do?
> * What do the lines in the `loop()` function do?

# Our first (second) program: Output!

So the first program we uploaded to the Arduino didn't do very much. It just booted up, and then went into a loop that didn't execute any instructions. While it was technically our first program, it's pretty boring and not terribly useful. Let's work on a programming fundamental: output.

One of the most important things a program can do is tell you something. It can be an answer to a math problem, a measurement, a search result, or anything, really. On a computer, output is usually displaying something on a screen like text or graphics. 

Text is the most basic kind of output most programs can generate. Arduinos don't have a lot of options for text output since they're just a chip, but they can send text over the USB connection to the computer they're connected to. So that's where we will start.

## Interacting with your Arduino over USB

1. Open the Serial Monitor in the Arduino IDE.

	You will notice some settings:
	
	* No line ending
	* 9600 baud
	* autoscroll on. 

	These are the default values, and they tell the Serial Monitor how to interpret the data coming over USB from the Arduino. We will cover some of this later, but for now just know that the defaults are good.

	There is also an input area to send a message to the Arduino. Serial output shows up in the window. Right now there's nothing because the board isn't doing anything. Let's fix that!
			
## Write a message to the computer from the Arduino!
		
1. Add the following line of code to the `loop()` function between the `{ }`: `Serial.print("Hello!");`

	Your loop() function should look like this:
	
	```Arduino
	void loop() {
		// put your main code here, to run repeatedly:
		Serial.print("Hello!");
	}
	```

	So what does this instruction do?
	
	- Calls the "print" function of the Serial library (more on this later)
	- Passes it an "argument" - which in this case is just some characters.
	- The Serial.print function will push the contents of your argument out over the open serial connection (USB).

	Now it's time to get your program onto the Arduino. First we will:
	
2. Verify the program (compile) with the check-mark button.
3. Any errors?
	
	If everything worked, you will see some text at the bottom of the Arduino IDE that looks something like this:
	
	```
	Sketch uses 1308 bytes (4%) of program storage space. Maximum is 32256 bytes.
	Global variables use 190 bytes (9%) of dynamic memory, leaving 1858 bytes for local variables. Maximum is 2048 bytes.
	```

	If something went wrong, you'll see something like this instead:
	
	```
	Lesson_1_-_Program_2:8: error: missing terminating " character
   Serial.print("Hello!);
   ^
/Users/nickcounts/Documents/Arduino/Lesson_1_-_Program_2/Lesson_1_-_Program_2.ino: In function 'void loop()':
Lesson_1_-_Program_2:9: error: expected primary-expression before '}' token
 }
 ^
exit status 1
missing terminating " character
```

This is called a compiler error, and it takes a little practice to get good at reading them. For now, you just need to know that it means the computer doesn't know how to interpret what you wrote and it will generally tell you where it had the trouble. 

In the example compiler error above, I forgot to close the `"` marks in my `Serial.print()` statement. The Arduino IDE will try to highlight the problem line for you in red. Note the last line of this error actually said there was a missing `"`. Sometimes errors can be trickier to find, and the messages can be a lot more cryptic. In general, your problems will be one of these:


### Common issues:

   * Spelling (includes capitalization!)
   * Forgot the `;` at the end of the line
   * Mismatched `()` or `""`  - all surrounding marks need to be in matched pairs.

Check your program carefully if you have an error message and fix it by making it match the code from step 1.

Once your program compiles without errors, it's time to upload it to the Arduino!

4. Upload the program by clicking the ➜ button.

	When the upload completes, the Arduino will reboot and start running your program - let's check out what the Arduino is saying!

# Testing your program

What do you see in the serial window. Is it working? Is anything happening?

Looks like it's just a blank screen. Your message isn't showing up. 
Hmm... why not?

Because I'm a jerk. There is a problem with the program I told you to write. We don't have an open/active serial connection because we never started one in `setup()`

I did this to you because I wanted you to learn an:

###Important lesson!

> **Just because it compiles and uploads, doesn't mean it works!**


Computers only do what we tell them. They let us make dumb mistakes as long as our dumb mistakes follow the rules of the language and syntax. If you ask it to do something that doesn't make sense, but you ask it correctly - well, it'll do something that doesn't make sense.

Now that I've tricked you into learning an important lesson, let's get this working. No more tricks for now.
			
## Setup a serial connection from your Arduino

1. Add the following code to the `setup{}` function: `Serial.begin(9600);`

  Your whole program should look like this now:
	
	``` Arduino
	void setup() {
	  // put your setup code here, to run once:
	  Serial.begin(9600);
	}
	
	void loop() {
	  // put your main code here, to run repeatedly:
	  Serial.print("Hello!");
	}
	```
	
### How and why it works
So what's going on with this `Serial.begin(9600);` line?

First, notice the number we passed as the argument to `Serial.begin()`. Does that number look familiar? Have we seen it somewhere earlier?

You got it, it's the baud rate from the Serial Window! For now we will use 9600 in our projects, but you can pick any baud rate you want as long as your serial window matches your code. 

So putting this line in the `setup()` function makes it so when the chip boots, it will open (or *"begin"*) a serial connection over USB at whatever baud rate you passed as an argument. (I keep saying argument, because that's the terminology you will see if you start reading documentation later on, so we might as well learn some new vocabulary while we're at it)
	
### Using Arduino's built-in commands

Arduino has a lot of instructions pre-made for you to use. They are organized into collections called Libraries. A library generally has some kind of theme - it's like a toolkit for solving certain kinds of problems. In this case, we are using the `Serial` library, which is Arduino's built-in library to handle sending messages over USB. 

`Serial` has [many useful functions](https://www.arduino.cc/en/Reference/Serial), but we will just use `begin()` and `print()` for now.

To call the `begin()` function from the `Serial` library, we use some programming syntax called "dot notation." First you write the name of the library, and then you add the name of the function you want using a `.` to join them like this:

```Arduino 
Library.function(argument)
```
It might seem backwards at first because you are putting the name of the recipient before the message. I like to think of it as Yoda speak. 

> "Serial, begin a session you will"

Ok, enough of that. Let's get back to our program!

## Running our first (second) program 

Let's do a quick recap.

You should now have a program that looks like this:


``` Arduino
void setup() {
  // put your setup code here, to run once:
  Serial.begin(9600);
}
	
void loop() {
  // put your main code here, to run repeatedly:
  Serial.print("Hello!");
}
```

and you should have been able to compile it without any errors. It's ready to be uploaded to the Arduino now. 

> **POP QUIZ!** - Ok, so what do we expect to see happen when we upload the program and run it?
>  
> Hints:
> 
> * Remember what happens when we get to the end of `loop()` ?

Now that you have taken a minute to think about what you expect to see:

1.  click the upload button and watch the Serial Window.
	
What stuff do we notice?
	Keeps printing your message forever.
	Prints all on the same line forever.
Want to make each message on a new line?
Serial.println("message");  // println is like "print line"
		
		
		
		