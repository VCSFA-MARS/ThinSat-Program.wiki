# Intro Lessons - Part 4: Working With the Serial Window
 
 Our first real program worked, but it probably didn't do quite what you were expecting.
 
 If you thought it would output this to the serial window:
 
 ```
 Hello!
 Hello!
 Hello!
 Hello!
 Hello!
 ```
 Over and over, forever, then you were undoubtedly surprised when it instead displayed:
 
 ```
 Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!Hello!...
 ```
 
 Why did it do that? Well, it turns out in computer land there is a special character that means "start a new line" and it's called - wait for it - the newline character. If you want to print something to the serial window and have the next output start on its own line, you need to add one to your `Serial.print()` statement. 
 
 Fortunately, this is such a common task that there is a special command that takes care of it for us!
 
 ```Arduino
 Serial.println("This line ends with an invisible newline character!");
 ```
 
 If you change your program so that `Serial.print("Hello!");` now reads `Serial.println("Hello!");` you will see every `Hello!` on its own line.
 
 `println()` is short for `print line` and most programmers pronounce it like "print lin." Now you'll be one of the cool kids when you talk to other programmers.
 
 ![Serial Monitor with println output](serial-println-hello.png)

Give it a shot right now. When you get bored printing the same message over and over, we'll move on to something [a little more fun](#reading-input-over-the-serial-monitor).
 
## Recap Time!

Let's summarize what we know about using the serial window:

1. Every program needs `Serial.begin(9600);` in the `setup(){}` function to open a serial connection at 9600 baud. Use the serial window (at 9600 baud) to interact with your Arduino.

2. You can write to the serial window using the open connection with `Serial.println()`

   ``` Arduino
   Serial.print("the next output will be on this line");
   ```
 
   writes to the serial window through the open connection and only outputs what you pass as an argument. 
  
3. You can add a newline character to your serial output with `Serial.println()`

   ```Arduino
   Serial.println("The next output will be on a new line");
   ```
 
Of course, we still haven't used the input window... let's fix that now

# Reading Input Over the Serial Monitor

The most useful thing a program can do besides generate output is to read input. Anytime click on a button or type something into a program you are passing input to the program. Arduino has many very useful inputs that we are not used to using. For example, it can use the voltage applied to one of its pins as an input.

We will come back to that in a later lesson. Let's learn how to type input to our Arduino over the serial window. You have probably noticed the text input area at the top of the Serial Monitor window. 

Have you already tried typing messages? Go ahead and send some stuff to the Arduino. What does it do?

With our current program, sending text from the Serial Monitor doesn't really do anything. It doesn't show up in the Serial Monitor, and the Arduino doesn't seem to notice it.

## Everything You Ever Wanted to Know About Serial Communications but Were Afraid To Ask

I promise this won't get too technical, but we should go over the basics of how `Serial` works.

The Arduino's open `Serial` connection is always listening for incoming messages like a guy waiting by the phone with a notepad. As soon as there is a call, he picks up, writes down everything the other person said, and hangs up the phone. When the next call comes in he does it all over again.

If you want to know what messages came in, you ask him. He will tear off the page with your messages and hand it to you. When the next phone call comes in, he'll start writing on a new sheet of paper.

In computer-speak, the notepad is called the `buffer`. Everything you send to your Arduino over `Serial` gets stored in the `buffer`. And it will wait there until you ask for it. 

That's why typing messages to your Arduino didn't seem to do anything. Your messages made it to the Arduino, but they're still in the `buffer`, waiting to be read.

## Reading buffered messages

Ok, now that the theory is out of the way, how do you get the messages from the Serial buffer? First we have to ask if there are any messages waiting. We do that by using:

```Arduino
Serial.available()
```

If there aren't any messages in the buffer, `Serial.available()` will return `0`. If there are, it will return a number that tells you how long your messages are.

### What on Earth is this "return 0" stuff?

Again, I promise we won't get too technical. All functions can send a message when they are finished executing. Whatever message they send is *returned* to whatever instruction called the function. For now, you can think about it like this:

`Serial.available()` is just like you asking "Serial, how long are the messages available in the buffer?"

- If there are messages, then `Serial.available()` will reply with a number that is bigger than `0` that tells you how many messages are waiting for you.
- If there are none, then `Serial.available()` will reply `0` because there are zero messages.


You probably noticed that I used the words `if` and `then` in both of those bullet points. Seems like it would be pretty handy to be able to carry out different instructions depending on what `Serial.available()` returns, right? Then it's time to introduce:

# Conditionals!

Contidionals is programming speak for logic that allows you to run some code if a condition is met, and not run other code. 

it lets us do things like:

* **if** the switch is **on**

* **then** print "The switch is on"
 
* **if not, then** print "The switch is off"

Now in our case, we want to see if there is a message waiting for us in the buffer. There are a lot of ways to check if we are in this condition, and as you get more experience you will start to see how different instructions can result in the same behavior. For now, we're going to pick a straightforward method that illustrates `if/then`.

## A Basic if-then statement in Arduino

```Arduino
if (Serial.available() > 0) {
    // there was a message waiting for us!
    // Code between these {} will only be
    // executed if the length of the serial message
    // is bigger than 0.
    
}
```

That looks like a lot of new, confusing syntax, but we've already been using some of it. The general form of an if/then statement in Arduino is `if (true-or-false-condition) { do this code if true; }`

Notice there are two things that are grouped by `()` or `{}`. They are similar but used for different purposes. Everything inside a () or {} gets treated as one block, or one group of instructions.

- `()` are used to keep all of your logical operators together. That just means whatever condition you want to test for before executing your code goes in the `()`.
- `{}` are used to keep all of the code together that is executed if the condition in your `()` is true.


## What is a logical operator?


Let's break down the `(Serial.available() > 0)` conditional. 

When your code runs, Serial.available() will spit out a number that tells you how long the message is in the buffer. It will be compared to `0` using the `>` symbol. You might remember that `>` is the symbol for "greater than."

As an example, we will pretend we have a buffered message with a length of 5. When the Arduino gets to `(Serial.available() > 0)` it will read it like this:

```
True or false: 5 is greater than 0?
```

Since 5 is greater than 0, it will turn the whole `(Serial.available() > 0)` block into `true` and it will run the instructions inside the `{ }`.

There are a bunch of different comparisons we can make:

- `> ` Greater Than
- `< ` Less Than
- `==` Equal to
- `!=` Not equal to
- `>=` Greater than or equal to
- `<=` Less than or equal to

We will use these more in later lessons. Each of these looks at the number on either side and returns true if the condition is met, or false if it is not. 

> **Note:**
> If you are wondering why "equals to" is `==` it is because the single `=` sign is used for [variable assignment](), which we will cover later.


## Back to reading our message from Serial

Now that we know how to check if we have any messages, how do we read them?

Arduino provides several commands for reading your serial messages, but we will focus on `Serial.readString()`

When you use `Serial.readString()` it is like you are saying "give me the contents of the buffer as a string." What's a string? We haven't talked about variable types, and we're not quite ready. For now, you just need to know that readString returns the contents in a printable form.

Now we can pass the results of `Serial.readString()` to `Serial.println()` and echo whatever we type to our Arduino back to the Serial Monitor!

Let's bring it all together in the [next section](intro-lesson-part-5).


