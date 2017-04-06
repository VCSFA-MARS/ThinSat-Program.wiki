# Let's make this calculator already!

I know, we went through a lot of detours getting here. Now we're going to pull it all together and make a simple working calculator. Since we're starting simple, our calculator will only add two integers for now.

## Starting our calculator program

Let's start fresh. 

1. Create a new program by clicking the "New" button on the Arduino IDE

    ```Arduino
    void setup() {
      // put your setup code here, to run once:
    
    }
    
    void loop() {
      // put your main code here, to run repeatedly:
    
    }
    
    ```

2. Start a `Serial` connection in the `setup()` function.

    Do you remember how this works yet? If not, don't worry. You can always steal working code from your old programs. And there's nothing wrong with looking things up if you forget. Here's the code:
 
    ```Arduino
    void setup() {
      // put your setup code here, to run once:
      Serial.begin(9600);
    }
    
    void loop() {
      // put your main code here, to run repeatedly:
    
    }
    
    ```

3. Add comments to loop() to remind us of the steps we need to take.

    This is a great way to start a program. It lets you think about what your program needs to do without worrying about all the `()` and `;`.
    
    To make our calculator, we want to do the following things:
    
    1. Ask the user for the first number and remember it
    2. Ask the user for the second number and remember it
    3. Add the two numbers together and remember it
    4. Print the new number that we remembered

    Ok, lets add each of those as a comment line. We can leave some space between each step for our code. When we're done, the comments will tell other programmers what our code is doing.
    
    ```Arduino
    void setup() {
      // put your setup code here, to run once:
      Serial.begin(9600);
    }
    
    void loop() {
      // put your main code here, to run repeatedly:
      
      // Ask the user for the first number and remember it
      
      // Ask the user for the second number and remember it
      
      // Add the two numbers together and remember it
      
      // Print the new number that we remembered
      
    }
    ```

## Filling in the details

This is gonna be cake now. Let's start by 

1. Asking for the first number. Take a moment and think about what instructions we need to make that work.

  Let's take this approach:

  1. Write a message to the user asking for a number
  2. Read the message from the user and save it to a variable
  3. Convert the saved message from a String to an int and save it as a variable
    
  Let's steal some more old code and put this together. We know how to check to see if there's something in the buffer. Remember our `if () {}` statement? We should be able to put our variable naming and saving inside the `{}` and we'll be golden, right?

    ``` Arduino
    void setup() {
      // put your setup code here, to run once:
      Serial.begin(9600);
    }
    
    void loop() {
      // put your main code here, to run repeatedly:
      
      // Ask the user for the first number and remember it
    
      if (Serial.available() > 0) {
        Serial.println("Enter the first number:");
        String userMessage = Serial.readString();
        int number1 = userMessage.toInt();
      }
      
      // Ask the user for the second number and remember it
      
      // Add the two numbers together and remember it
      
      // Print the new number that we remembered
      
    }
    ```

    What's even better is that since the next step is basically the same thing, we can copy-paste the code we just wrote and simply change the variable name!

2. Ask for the second number

    By just changing the variable int number1 to int number2, we can reuse our code.

    ```Arduino    
    void setup() {
      // put your setup code here, to run once:
      Serial.begin(9600);
    }
    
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
      
      // Print the new number that we remembered
      
    }
    ```
    
    Jeez this is a breeze! And we definitely know how to do the last two steps:
    
3. Add the two numbers together and remember it.

  We remember that addition is just number1 + number2. Now let's make a new variable to hold the answer and set it equal to number1 + number2. 
    
  Wait a second, we don't want the same problem we had before. Let's make sure we use the right data type for the variable that holds our answer.
  
  Now, what will we call the variable that stores the answer... hmm....
  
  ```Arduino  
    // Add the two numbers together and remember it
    int answer = number1 + number2;
  ```

4. Print the answer to the Serial Monitor!

  Alright, last but not least. We just have to print the answer to the Serial Monitor. We've done this a bunch. Piece of cake.
  
  ```Arduino
    // Print the new number that we remembered
    Serial.print("The answer is: ");
    Serial.println(answer);
  ```

## Our simple calculator

All done! Your program should look like this:

```Arduino
void setup() {
  // put your setup code here, to run once:
  Serial.begin(9600);
}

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

## Compile, Upload, and Do Some Addition!

This is pretty great, right? You made a simple calculator. Sure, it's not as fancy as a calculator you can buy in a store, but you made it

Wait. What's that? Oh... It didn't work? You got a lot of compiler errors like this?

![Compiler error: number1 was not declared in scope](program-5e-compiler-error.png)

I promise someday I'll stop doing this to you. But this is a really common error, and it can be hard to understand when you are just starting out. Let's go through this error together so you understand why it is happening, how to avoid it, and most importantly how to fix it when you mess up!

We will absolutely make this program compile and run in the [next lesson](intro-lesson-part-10).
