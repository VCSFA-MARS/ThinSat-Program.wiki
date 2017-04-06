# Fixing Frustrating Errors

Sometimes programming is really frustrating. Especially when your tutorials trick you into making a mistake that causes a giant, incomprehensible mess of a compiler error.

If you feel like this, I totally understand:

![Mark Whalberg smashing his computer](frustrated-animation-2.gif)

Before you defenestrate your computer, let me explain why I did it.

## Variables have a scope

There are a lot more details about variables that we haven't covered yet. It's an awful lot to take in all at once. The last concept we will need for a long time is what programmers call `scope`.

Scope is a funny term - it basically means "the part of your code where the variable exists."

You might be thinking "Can't my whole program see a variable after I define it?"

Well, no. Or more correctly, not necessarily. In fact, almost never. 

Now you're probably thinking "That's dumb. If I make a variable, I want my whole program to be able to see it!"

Well... no, you probably don't. Not really. Almost never.

## How scope works

Remember waaaaaaaaay back at the beginning when we were going over the [basic structure of programs](intro-lesson-part-2#basic-program-elements-and-structure)? We said that every Arduino program has to have two functions `void setup(){ }` and `void loop(){ }`.

In that old lesson we said that the curly braces after `setup()` and `loop()` hold all the instructions that make up each function. They act like a container... like tupperware for code. In fact, it's not just the `{ }` that surround a function. Any set of `{ }` act like a container.

What does a container do in real life? Well:

1. It keeps things together. Keeping things together keeps them organized, and that's true for programs too. We've already seen this in action. What else?

2. It keeps things inside. It keeps them from geting out. Maybe it's a container of soup, so it keeps it from spilling and making a mess. Same thing with programming. The `{ }` container keeps everything inside from getting out and making a mess in the rest of your program.

3. Last but not least, containers keep things out. Maybe it's keeping ants out of your food when you're on a picnic. Well, programming does the same thing. Believe it or not, keeping the rest of your program out of a function can keep the bugs away!


## Why scope is a thing

Now you're probably thinking "this is bogus. How can you say that variable scope keeps bugs out when it obviously just caused a bug!"

Compiler errors are the best kind of bug you can have in your code. Why? Because they are **obvious**. When you have one, you will know. The Arduino IDE will yell at you, and it won't let you continue until you fix it.

The worst bugs are the kind you don't see. They happen when your code compiles and is uploaded, but it doesn't work the way you expect. These bugs are *much harder* to track down and squash.

So how does it help?

Remember that basically every instruction we use is a `function`. When we call `Serial.println()` there is a whole lot of code that happens out of our sight. Inside the `println()` function code there are a bunch of variables, each with their own name. 

### Thought experiment

Let's think about what would happen if variables were available everywhere in a program. Imagine that `println()` has a variable called `message` where it stores the raw 1s and 0s it is going to send over the USB.

Now imagine that you wrote a program with a `String` variable called `message` that you are using to store a message from your user.

If your `loop()` function *and* the `println()` function both saw the same thing called `message` it could be quite a mess. Think of these steps:

1. Your String `message` = "Luke Skywalker"
2. You make a call to `Serial.println("X-wing");`
3. The `println()` function turns "X-wing" into a bunch of 1s and 0s and saves it to `message`. But becasue every variable is available everywhere, it's the same `message` as in 1!
4. Now `message` = 1001010101011010010101111010100101010 or some crazy garbage like that. 

Remember Luke Skywalker? No you don't. And neither does the program. It's gone, overwritten by another function because the names were the same.

Do you know what the variable names are in all the functions your program uses?

I don't either.

## How to work with scope

There are many more reasons that scope is important. Besides, it's a thing. We can't fight it. So we need to understand how to go with it.

Since variables don't cross the function `{ }` blocks, how do you get information between functions? The best way is to pass information to your functions as an argument. That's exactly what's happening when you put `9600` in the `()` for `Serial.begin(9600)`

Cool, so we've been using it all along?

Yeah, we have, but mostly because we can't avoid it. So why did our calculator break? Look at your code again. Where did we define our `number1` and `number2` variables?

Here's the code for the `loop()` function:

```Arduino
void loop() {
  // put your main code here, to run repeatedly:
  
  // Ask the user for the first number and remember it

  if (Serial.available() > 0) {
    Serial.println("Enter the first number:");
    String userMessage = Serial.readString();
    int number1 = userMessage.toInt();
  }
  
  // Ask the user for the second number and remember it

  if (Serial.available() > 0) {
    Serial.println("Enter the first number:");
    String userMessage = Serial.readString();
    int number2 = userMessage.toInt();
  }
  
  // Add the two numbers together and remember it
  int answer = number1 + number2;
  
  // Print the new number that we remembered
  Serial.print("The answer is: ");
  Serial.println(answer);
}
```

Look at that. We defined our variables ***inside*** the `{ }` of an `if` statement! From what we just learned, we know that those poor variables can't escape the `{ }` container of the `if` statement.

So what's the solution? How do we make this work!?

There is one more detail to the the way `{ }` work. If `{ }` are *nested* so that there are outer and inner `{ }` then the inner `{ }` will can see variables defined in the outer `{ }`. And to make it just a tiny bit more confusing, there is an invisible set of `{ }` around your entire program. We need a visual:

```Arduino
// any variables defined above the setup() function are called global variables 
// and can be seen by every function in your program.

int NumberForEveryone = 47;

void setup() {
  // all code inside the setup() { } can see the NumberForEveryone.
  
  // Any variables defined in a function's outer-most { } can be 
  // seen anywhere in the function. This is called a local variable.
  
  int NumberForSetupOnly = 100;

}

void loop() {
  // NumberForEveryone is visible to code in loop()
  // NumberForSetupOnly is hidden to code in loop()
  
  int NumberForLoopOnly = 36;
  
  if () {
    // NumberForLoopOnly is visible inside if { }
    
    int NumberForIfBlockOnly = 0;
  
  }
  
  // NumberForIfBlockOnly is not available

}
```




