# Intro Lessons - Part 5: Serial Input - Bringing it all together

Let's write our first *interactive* program!

It will listen for messages from the Serial Monitor and send them back to us so we can see they came through correctly.

This will use everything we've learned so far. Here is an outline of our new program steps:

1. Start a serial connection using `Serial.begin()` in the `setup(){ }` function

2. Check the serial buffer to see if there is a message (length is greater than 0 )

3. If so, then read the serial buffer with `Serial.readString()` and send it to the Serial Monitor with `Serial.println()`

Ready? It's coding time.

## Writing our third program

1. Start a new program by clicking `File -> New`, or by clicking the "New" button in the Arduino IDE toolbar.

2. Start your serial connection by the line `Serial.begin(9600);` to the `void setup() { }` function.

3. Write an empty if conditional block inside the `void loop() { }` function.

  Your empty if conditional block will look like this:

  ```Arduino
	if () {

	}
  ```

4. We only want to run our code if the buffer's message length is greater than 0, so let's add that check as our conditional:

  ```Arduino
	if (Serial.available() > 0) {

	}
  ```

  We're really close now. Remeber that whatever is between the `{ }` from the `if` statement will only run if our condition is met. Now we just need to:

5. Write the message contents to the Serial Monitor when there is a message in the buffer by adding `Serial.println(Serial.readString() );` between the `{ }` of the `if	` statement.

  ```Arduino
	if (Serial.available() > 0) {
	  Serial.println(Serial.readString() );
	}
  ```  

6. Profit. Now it's time to compile and upload.

  Your program should look like this:

  ```Arduino
  void setup() {
      // put your setup code here, to run once:
      Serial.begin(9600);
  }

  void loop() {
      // put your main code here, to run repeatedly:
      if (Serial.available() > 0) {
        Serial.println(Serial.readString() );
      }
  }
  ```

## Running our third program

If everything went well from the last section, bring up your Serial Monitor and type something into the text box at the top. When you are done, you may either click "Send" or simply press enter to push your message to the Arduino.

if you send `I just typed this`, for example, it should return something like this:

![](program-3-sample-output.png)


Not too shabby, eh? Let's tweak this a little bit. Why don't we have the Arduino tell us "You typed: " and then print our message.

Do you have any ideas how to make this happen? There are many approaches, but we already know everything we need. Remember the difference between `Serial.print()` and `Serial.println()`?

All we need to do is add one `Serial.print()` statement to our `if() { } ` statement.

Why don't you give it a shot on your own and we will look at the solution and and write a small calculator program in the [next section](lesson-6).


***

Bujold notes:

https://github.com/adafruit/Adafruit_SSD1306/archive/master.zip
