# Why did the calculator break?

Alright, what's going on with the code from last lesson? We're pretty sure 5 + 5 is not 55. And it seems unlikely that the computer is *that bad* at math.

Do some experiments with different numbers. Do you see a pattern?

Try entering `1234` as your number. The output should be `Your number + 5 = 12345`

It looks like instead of adding the numbers together, we are just adding 5 to the end of our number! What kind of math is this?

It turns out it isn't really math. Remember a while ago when I said you don't have to worry about what a String is until later? Well, later is now. So let's get this sorted out.

# Data Types

This has the potential to be confusing, but we'll try to keep it basic to start. You've probably heard that all information in a computer is made up of 1s and 0s called [binary](https://en.wikipedia.org/wiki/Binary_number).

What we need to understand is that a group of 1s and 0s doesn't necessarily mean anything by itself. The computer needs to know what kind or *type* a piece of binary is so it can decode it properly. Let's try to clear this up with an example:

## What are data types?

Let's say we want the computer to remember the number 10 (ten). Seems straightforward, right? But let's look at some different things `10` could be.

1. A **value** - what you think of normally when you do math

   Values can actually have all kinds of different forms (types). They can be:
   - An integer (no decimal point, but can be negative)
   - A positive number (can't be negative)
   - A number with a decimal point (floating point)

2. The **characters** 1 and 0 in that order (like what you would type or print)

   In this case 10 isn't one number, it's actually two separate characters grouped together. And they can be grouped as
   
   - A group of **characters** (called a `char array` - more on that later)
   - A **String**, which is a special grouping of characters with a set of convenient tools we can use.
   
There are a bunch more details to this, and we won't get lost in the nitty-gritty. But we've been ignoring this detail so far, so let me show you what's been happening under the hood

## Arguments, return types, and functions - oh my

Remember when we [talked about](intro-lesson-part-2#basic-program-elements-and-structure:) `void setup()`? How about how we've been [passing 9600 as the argument](intro-lesson-part-3#how-and-why-it-works) to `Serial.begin()`? 

It turns out that all functions expect their arguments as a specific type and return values as a specific type. `Serial.begin()` is expecting an integer. Since we just typed in the number, the Arduino IDE took care of the type for us.

Here is an example of how the computer stores 10 as 3 different types:


| Type | Binary |
|------|--------|
| int ( 10 ) | 00001010|
| float ( 10.0) | 01000001001000000000000000000000 |
| char '10'| 00110001, 00110000 |

Pretty big difference, right? So from now on we'll need to pay a little attention to data types. The ones we will use primarily are:

| Type | Description |
| ---- | ----------- |
| void | nothing! - literally nothing. We only use this when we are defining a function and don't want it to return anything |
|bool | bool is short for boolean, which means true or false. A bool is a single bit. 1 for true, 0 for false|
| int  | an integer - by default this is a 16-bit signed integer which means we can hold values between −32,767 and +32,767. Should be enough, right? |
|float | a 32-bit representation of a decimal. Can have a value between -3.4028235E+38 and 3.4028235E+38. Good grief.
| char | an 8-bit signed integer for storing the character's ASCII code. Lot's more on this later. Is technically a number between -128 and 127 |
| String | A class that contains a bunch of characters. No particular limit on length other than the memory in the Arduino's chip. What's a class? More on that later. |


You won't need to memorize these now. We just need to understand that the Arduino cares about the type becasue that's how it decides what all the 1s and 0s mean in its memory.


# Getting into trouble with types

Remember the math operators `+`, `-`, `*`, and `/` we talked about earlier? They are actually a special kind of function. Instead of having to put the numbers we want to add inside `()` like `add(2, 2)` it looks for whatever is on either side as its argument.

Since all functions care about the type of the arguments you pass it, the math operators do too. They look at the data types and perform their math based on that type. That's because the rules a computer chip follows for adding the 1s and 0s that make an integer are different than the rules for a float (decimal).

Luckily we don't need to know any more than that. But it can be confusing the first time you see it. For example, look at this program output:

![Math that looks wrong but is right](math-example-output-data-types.png)

## 4 / 3 = 1... What the @#$%@#%$?

![Why, computer, why!?!?](frustrated-animation-1.gif)

Argh. But yes, that's actually right because we were doing *integer division*. Notice how 4.0 / 3.0 gives a more reasonable 1.33. That's because when the Arduino IDE sees the decimal points in `4.0 / 3.0` it knows we need *floating point* division and automatically picks the correct representation and math function for us.

But wait, ***why*** did our calculator break? How is 5 + 5 = 55?

The `+` operator looked at the data type returned by `Serial.readString()` and used a special function just for Strings. In the String addition case, strings get joined when you add them.
I
It turns out we accidentally learned how to join two pieces of text using the `+` operator. Cool, right? If you make a new program that looks like this:

```Arduino
void setup() {
  // put your setup code here, to run once:
  Serial.begin(9600);
  Serial.println("Enter some text and I will add it to 'Arduino'");
}

void loop() {
  // put your main code here, to run repeatedly:
  if (Serial.available() > 0) {
    Serial.print("'Arduino ' + your text = ");
    Serial.println("Arduino " + Serial.readString() );
  }
}
```

Then run the program and send `is neat!` over the Serial Monitor, it will do this:

![Example of string addition](program-4c-output.png)

Joining Strings (programmers call it [concatenation](https://en.wikipedia.org/wiki/Concatenation)) can be very useful, but not for our calculator.

We need a way to be sure our numbers the right data type so that the `+` operator does the kind of math we want. As always, there are a bunch of approaches. One involves introducing *variables* - but we're not quite there yet. 

Instead, let's look at some other cool things that `Serial` can do in the [next lesson](intro-lesson-part-8).
