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

Let's take a look at the new program you [compiled and uploaded](intro-lesson-part-1##sending-a-program-to-your-arduino) in the last lesson.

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

Continue to the [next lesson](intro-lesson-part-3) to see if you're right!		
		
