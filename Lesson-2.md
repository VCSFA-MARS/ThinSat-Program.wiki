

Now that you have the Arduino IDE up and running, we will make our first program and upload it to the Arduino.

## Understand the Basic Program Building Blocks

Arduino programs, called sketches, are written in a variant of the C++ language. If you don't know any coding languages, don't worry. We'll go over everything you need to know to get going.

You can think of a program as a list of instructions for a computer to follow. There are some rules the computer follows as it reads, understands, and tries to follow those instructions.

### The Basic Rules:

1. Top to Bottom

	The computer will go line by line, from top to bottom, and follow each instruction. There are exceptions to this that we will learn about later, but in general, your program instructions will be executed sequentially.

2. Spelling Counts - Always!

	In order for the compiler to understand you, you have to spell things the same way every time, including capitalization and spaces. It means that `print` and `Print` would be two different instructions, and `apple_pie` is different than `apple pie`.

3. Format Matters

	Every language has a syntax. This just means a set of rules for how to write the instructions, and how the computer will understand them. It's kind of like punctuation and grammar for programming. There aren't a lot of rules, but you have to follow them or the computer will get *very* confused.

	We will cover the specifics later, but some here are some key points:
	* Every instruction ends with a `;` just like how sentences end in a period.
	* Every parentheses `()`, curly bracket `{}`, square bracket `[]`, and quote `""` must be closed. For example, every `{` needs eventually needs to be followed by a `}`.
	* Any text following `//` is ignored by the program, and is called a "comment". Comments are important for clarity, you can leave notes for yourself and others to better understand the code. You can also use the comment to temporarily hide parts of code without erasing them completely, this is great for testing. You will see more examples of this.  

 The Arduino IDE has some tools built in that help you catch most of these problems. And once you've made the mistake once or twice, you'll know what happened and how to fix it.

### Basic Program Elements and Structure:

Let's take a look at the empty program you [compiled and uploaded](intro-lesson-part-1#sending-a-program-to-your-arduino) in the last lesson.

![Arduino IDE with a new program in the editor window](new-program-window.png)

At the highest level, Arduino programs are made up of functions, which are smaller programs inside your program.

Every Arduino sketch must have these two functions: `setup()` and `loop()`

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

is the main container for the instructions that make your program execute your intent.

Your Arduino will execute everything in curly braces for `void setup()`first. This is where you perform all of your setup steps, such as defining variables.

The code will then perform everything between the curly braces in `void loop()`, and then restart the loop.

For example, look at this example code called "Blink" that turns an LED light on and off:

```
// the loop function repeats over and over again forever
void loop() {
  digitalWrite(LED_LIGHT, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);                       // wait for one second
  digitalWrite(LED_LIGHT, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);                       // wait for one second
}

```

> **REVIEW**
> * What does the `void setup()` function do? How many times does it run?
> * What does the `void loop()` function do? How many times does it run?
> * In the above Blink example, what do you expect the LED light to do next?

Continue to the [next lesson](lesson-3) to see if you're right!		
