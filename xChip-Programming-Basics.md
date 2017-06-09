Now that we've installed the necessary drivers and libraries for the xChips, we will move into the basics of programming the chips.

> NOTE: For reference, this material is also covered in the Arduino [Lesson 2](Lesson-2).


## xChip Programming Using Arduino IDE

The CW01 xChip contains the xSystem MCU, which is used by the xSystem to run its own program. The MCU is contained by the ESP8266 WiFi chip. Arduino IDE supports the ESP8266, so we can write a program to our xSystem just like we would write a program to an Arduino system.

Arduino programs are referred to as "sketches" and are written in a variant of the C++ language. Sketches are essentially a list of instructions for our xSystem to follow--we can use sketches to get our xSystems to display information on the LED, measure weather and light parameters, or accomplish any other function achievable with xChips. To write these sketches, we must follow some rules the Arduino IDE follows as it reads, understands, and uploads these instructions to the xSystem.



### The Basic Rules of Arduino language:



1. Top to Bottom

    The computer will go line by line, from top to bottom, and follow each instruction. There are exceptions to this that we will learn about later, but in general, your program instructions will be executed sequentially.



2. Spelling Counts - Always!

    In order for the IDE to understand you, you have to spell things the same way every time, including capitalization and spaces. It means that `print` and `Print` would be two different instructions, and `apple_pie` is different than `apple pie`.



3. Format Matters

    Every language has a syntax. This just means a set of rules for how to write the instructions, and how the computer will understand them. It's kind of like punctuation and grammar for programming. There aren't a lot of rules, but you have to follow them or the computer will get *very* confused.

    We will cover the specifics later, but some here are some key points:

	* Every instruction ends with a `;` just like how sentences end in a period.

	* Every parentheses `()`, curly bracket `{}`, square bracket `[]`, and quote `""` must be closed. For example, every `{` needs eventually needs to be followed by a `}`.

	* Any text following `//` is ignored by the program, and is called a "comment". Comments are important for clarity, you can leave notes for yourself and others to better understand the code. You can also use the comment to temporarily hide parts of code without erasing them completely, this is great for testing. You will see more examples of this.  



 The Arduino IDE has some tools built in that help you catch most of these problems. And once you've made the mistake once or twice, you'll know what happened and how to fix it.



### Basic Program Elements and Structure:



Let's take a look at what happens when you open a new sketch in the IDE.



![Arduino IDE with a new program in the editor window](new-program-window.png)


You should see a window like the one above, where we have two empty *functions* called `setup()` and `loop()`. Functions are essentially mini programs within the entire sketch that we can call on. For now, you just need to know that every Arduino sketch must have the two functions `setup()` and `loop()`.


```Arduino
void setup() {

	// put your setup code here, to run once:

}
```

The code above will contain everything you want to happen immediately when your Arduino first turns on, and the code below will contain the instructions that execute the intent of the program.


```Arduino
void loop() {

	// put your main code here, to run repeatedly:

}
```

Your Arduino will execute everything in curly braces for `void setup()` first. This is where you perform all of your setup steps, such as defining variables. These steps are each executed just once.


The code will then perform everything between the curly braces in `void loop()`, and then restart the loop again.



For example, look at this example code called "Blink" that turns an LED light on and off in an Arduino circuit:



```
// the loop function repeats over and over again forever

void loop() {

  digitalWrite(LED_LIGHT, HIGH);   // turn the LED on (HIGH is the voltage level)

  delay(1000);                       // wait for one second

  digitalWrite(LED_LIGHT, LOW);    // turn the LED off by making the voltage LOW

  delay(1000);                       // wait for one second

}
```

In our [first xChip lab](xchip-lab-1), we will write our first xSystem program and learn more about xChip libraries, functions, and integration.
