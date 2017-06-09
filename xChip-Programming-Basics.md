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



## Interacting with the xChip Over USB

When writing a sketch, we must eventually upload the finished code to our xSystem in order to program it. When we have code to upload, we program the xSystem using our computer's USB port. Our xSystem should always include the [IP01](xchip-IP01-usb-interface) USB interface chip, which is what we plug into our computer's USB port.

When we have a program ready, we will take our xSystem and plug in its IP01 into our USB port. We then have to check two things in our our IDE toolbar:
1. Under Tools>Board, select "Generic ESP8266 Module". If this option is not listed, go to "Board Manager" instead, search for ESP8266, and install.
2. Under Tools>Port, make sure the correct port is selected.


In our [first xChip lab](xchip-lab-1), we will write our first xSystem program and learn more about xChip libraries, functions, and integration.
