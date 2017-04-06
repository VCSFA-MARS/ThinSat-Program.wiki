# String Theory

In the last lesson we learned about data types. Now we know that an 5 is different if it's an `integer` or a `String`. Let's look a little closer at  [Strings](https://www.arduino.cc/en/Reference/StringObject) and see if we can turn a string into an integer.

## What's in a string?

Do you remember last time we said a `String` is a *class* when we were [talking about data types](intro-lesson-part-7#arguments-return-types-and-functions---oh my)? We said "more on that later." Well now is later.

Classes are an important part of something called [Object-Oriented Programming](https://en.wikipedia.org/wiki/Object-oriented_programming) (or OOP). That's a deep topic for another day, but we will be taking advantage of some of the benefits of OOP.

When we use a `String` in Arduino, it is a little more than just a special way to read the 1s and 0s like `int` or `float`. It is actually one big package that holds a list of characters (the data) and functions that work the list of characters.

The terminology is a little dense if you read the documentation. For example: when you are doing something with a `String` you are actually using an `object` that is an `instance` of the `String` `class`. 

It's a lot to take in. We won't worry ourselves with `instances` right now. Classes are like templates for making objects. 

### An example String object:

I think an example will help clear this up. 

We use text all the time. Think about some of the different things we do with text all the time. Here are some examples:

* **Search** - find some text in a lot of other text
* **Replace** - replace a word with another word
* **Compare** - are two words the same?
* **Change capitalization**
* **Sort** - Alphabetize
* **Count** - how many words or letters?

Maybe you don't do all of these a lot, but you've probably done all of them at some point. 

If you wanted to count the letters in a piece of text you would have to go through each letter yourself and count them up, right? Wouldn't it be great if you could just ask the text how many letters it had?

That's exactly what objects let you do. Instead of giving a bunch of text to some other function (that you might have to write!) to count up all the letters, you use one of the object's built-in functions at ask it to count its own letters.

If we're going to use these tools, we're gonna have to start using variables. What are variables? Thought you'd never ask.

## Variables and Names

When you are writing a program, it's really useful to be able to name a piece of data. This lets you reuse the same information without having to reload it or ask for the same input over and over. It can also make it a lot easier to read a program. What does that mean?

Let's say you want a program to ask for the user's name and remember it so you can print the name whenever you send a message over Serial. 

### Life without variables

Let's look at some of our old code again:

```Arduino
void loop() {
  // put your main code here, to run repeatedly:
  if (Serial.available() > 0) {
    Serial.print("You typed: ");
    Serial.println(Serial.readString() );
}
```

If we play "follow the data" maybe we'll see where our data ends up so we can reuse it later. Ok, when we use `Serial.readString()` to read our Serial buffer messages this is what happens:

1. `Serial.readString()` pulls all the data out of the buffer. It then:
2. Bundles it up as a `String` object and:
3. Passes it right to `Serial.println()` which:
4. Takes the `String` and pushes the contents out over the USB connection to your Serial Monitor.

Great. So did you follow the data? Is it still in the Arduino somewhere where we can use it?

Nope. It's gone. It was pushed out over USB and immediately forgotten. Bummer right? If only we could tell the Arduino to make a copy of the `String` so we can use it later.

What we need to do is:

### Define a variable

A variable is just a named piece of data. It can have any data type we discussed earlier. You even get to pick the name. They're pretty easy to get going, but there are a few minor rules:

1. Every variable has to have a data type
2. Spelling and capitalization count
3. Some words are already taken and you can't use them (you can try, but bad things usually happen).
4. Variable names shouldn't start with a number
5. To add a variable to your program you use the form `dataType varaibleName = value;`

That's not too bad, right? Here are some examples:


```Arduino
String myName = "Luke Skywalker";
int lengthOfWomprat = 2;
bool hasTheForce = true;
```

Let's break that down. First created a `String` called `userName` and said it will hold "Luke Skywalker" as its contents. Then we made an `integer` called `lengthOfWamprat` and set it equal to 2. Finally we made a `boolean` called `hasTheForce` and set it to `true`.

We could have named our variables anything. In fact, the computer throws away your variable names when you compile the code and converts them to names it understands. By picking good, descriptive names for your variables you can make your code a lot easier to read. Sometimes it's hard to make a good variable name, and sometimes bad variable names make it hard to debug a program.

Once you have written these in your program, the variable name "stands in" for the contents. So you could do things like this:

```Arduino
void setup() {
  // put your setup code here, to run once:
  Serial.begin(9600);

  String userName = "Luke Skywalker";
  bool hasTheForce = true;

  Serial.println("His name is " + userName);
  
  if (hasTheForce) {
    Serial.println("The force is strong with him");
  }
}

void loop() {
  // put your main code here, to run repeatedly:
}
```

See how some of that code almost reads like a sentance? Check out `if (hasTheForce) { Serial.println(); }`. You could probably have guessed what that line did before you started these lessons!

Alright, compile your code and upload it. Your program will do this:

![](skywalker-output.png)

Cool, right? Now let us witness the power of this fully armed and operational String Object!

## You down with OOP?

In the program above, we have a variable named `userName` and it's data type is `String`. Since we know that Strings are objects, we can use some of those fancy object functions. Here's a quick list from the [documentation](https://www.arduino.cc/en/Reference/StringObject):

* equals()
* equalsIgnoreCase()
* length()
* toInt()
* toFloat()
* toLowerCase()
* toUpperCase()
* trim()

What if we want to count the letters in our user's name?

We use `length()` - and we do it with dot notation, just like we with `Serial`.



```Arduino
void setup() {
  // put your setup code here, to run once:
  Serial.begin(9600);

  String  userName        = "Luke Skywalker";
  bool    hasTheForce     = true;

  Serial.println("His name is " + userName );
  
  Serial.print("Name length: ");
  Serial.println(userName.length());
  
  if (hasTheForce) {
    Serial.println("The force is strong with him");
  }

  userName.toUpperCase();
  
  Serial.println("Shouting his name looks like " + userName);
}

void loop() {
  // put your main code here, to run repeatedly:
}
```

Some object functions return something and do something to the data in the object. `toUpperCase()` is an example of a function that modifies the data.

When you use `userName.toUpperCase()` you are saying "Hey, userName object, make all your letters capitals."

Try the program above. It should give you something like:

![](skywalker-output-2.png)

Ok, we finally have all the pieces we need to fix our calculator program in the [next lesson](intro-lesson-part-9)!
