# Intro Lessons - Part 6: A Simple Calculator

Did you get it to work? Bonus points if you got it without looking up an answer. If you didn't get it, don't worry. It just takes a little experience. You'll be solving programming problems before you know it. Speaking of solutions to problems, here is a solution to the [challenge from part 5](intro-lesson-part-5#running-our-third-program):

```Arduino
void setup() {
    // put your setup code here, to run once:
    Serial.begin(9600);
}

void loop() {
    // put your main code here, to run repeatedly:
    if (Serial.available() > 0) {
        Serial.print("You typed: ");
        Serial.println(Serial.readString() );
    }

}
```

Does that make sense? See how we used the lack of a newline in `Serial.print() `to our advantage? You can make longer, more complicated serial outputs by using a bunch of `Serial.print()` statements in a row and finishing with a `Serial.println()` to clean up the output. Neat, right?

## An Electronic Abacus

Ok, now for a simple calculator program. And I mean simple. To start we will only be able to add two numbers together. But to do this, we will learn about mathematical operators, handle multiple inputs, and finally talk about variables.

> **Note:** If you think having only addition is lame, you might be surprised to know that addition is technically the only math function computers can do. [Even subtraction in a computer is done by addition](https://en.wikipedia.org/wiki/Method_of_complements). Seriously. All other math performed by even the biggest supercomputer is made up of many, many addition operations. 


### Fun with Mathematical Operators

Doing math in a program is usually pretty straightforward. Everything should feel very familiar or basic arithmetic. The operators are:

* `+` Addition
* `-` Subtraction
* `*` Multiplication
* `/` Division
* `^` Raised to the power of

That probably looks pretty familiar, except maybe `*` instead of `x`. How does this look in a program?

If you want to add 5 + 3, that's literally what you type: `5 + 3`

The computer will try to follow standard order of operation. Remember "Please Excuse My Dear Aunt Sally" from algebra? The computer will do math in the following order:

1. Parentheses
2. Exponents
3. Multiplication
4. Division
5. Addition
6. Subtraction

So if we want to add 4 and 6, and then divide the whole thing by 2 is it:
`4 + 6 / 2` or `(4 + 6) / 2`?

Yep, it's `(4 + 6) / 2`. 

Pretty easy, right? At this rate will have a calculator in no time.

## Test Program

Let's do a quick proof of concept program.

Our program will:

* Tell you it will add 5 to any number you give it
* Ask you for a number
* Print the answer to the problem

We already know how to do all of this! Let's get coding.

First, let's steal code from ourselves to make this easier. We can tweak our last program and turn it into this test calculator.

1. Start a new program and paste in the code from our last challenge:

   ```Arduino
   void setup() {
        // put your setup code here, to run once:
        Serial.begin(9600);
    }
    
    void loop() {
        // put your main code here, to run repeatedly:
        if (Serial.available() > 0) {
            Serial.print("You typed: ");
            Serial.println(Serial.readString() );
        }
    }
   ```
  
2. Print our message "Enter a number and I will add 5" so the user knows what's going on.

   Where's a good place to add this code? 
    
   * If we put it inside our `if` statement, it won't be displayed until *after* we type a number, so that's no good.
   * If we put it in the `void setup()` function *outside* of the `if` statement, it will print a bajillion times while the Arduino is waiting for us to type something. That's not great either.
   * What's a section of code that only runs once?

   ```Arduino
    void setup() {
        // put your setup code here, to run once:
        Serial.begin(9600);
        Serial.println("Enter a number and I will add 5");
    }
   ```

3. Wait for a number to be entered. 

   Our program is already doing this. Cool, right? It's just waiting for us to send it a number. Let's move on to the next step.
  
4. Print the answer.

   This should be a piece of cake. We know how to add, and we know that Serial.readString() returns whatever we type. So, we should be able to print `Serial.readString() + 5` and we win at programming. 
  
   Let's add "Your number + 5 = " before the answer to make it easy to read. Here we go:
  
   ```Arduino
   void loop() {
         // put your main code here, to run repeatedly:
         if (Serial.available() > 0) {
             Serial.print("Your number + 5 = ");
             Serial.println(Serial.readString()  + 5);
         }
   }
   ```

   Crushing it. See what we did there? Since Serial.readString() is giving us whatever we send to the Arduino, we can just add 5 right inside the parenthesis and print the answer straight to the Serial Monitor. 
  
5. Compile, upload, and test it out.
  
   Enter a simple number into the Serial Monitor. I'll use 5.
  
   ![Example output from our program. Something isn't right](program-4a-sample-output.png)

   Hmm... That doesn't seem right, does it? What's going on?
  
   Let's find out in the [next lesson](intro-lesson-part-7).
