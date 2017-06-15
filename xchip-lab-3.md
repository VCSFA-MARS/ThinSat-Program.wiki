# Lab 3: Altitude and Pressure

To perform this lab you will need:
1. IP01 xChip- USB module
2. CW01 xChip- WiFi module and processor
3. OD01 xChip- OLED display module
4. SW01 xChip- Humidity, Pressure, and Temperature Sensor
5. 3 connector pieces
***

### Assembly

Click your pieces together using the connector pieces. Again, the xChips can be plugged together in any configuration, and the xSystem will work no matter which chips are attached where. Compared to Lab 2, we will simply be replacing the SL01 with the SW01 xChip.

![Lab 3 Setup](tutorial-images/lab-3-setup.jpg)


## The SW01 "Weather" xChip

Our SW01 xChip has many different capabilities, but we will begin by using just two: pressure measurement and altitude calculation. The SW01 can tell us the air pressure from a range of 300 to 1100 hPa (1 hPa = 100 Pa). Since air pressure is directly related to altitude, our sensor can use its own pressure reading to calculate the current altitude for us. This output will be given in meters above sea level.

![SW01 Chip](xinabox-images/SW01.png)

The SW01 xChip, shown above, makes use of the Bosch BME280 Environmental Sensor (the metal square in the middle of the chip). The datasheet can be found [here](https://cdn-shop.adafruit.com/datasheets/BST-BME280_DS001-10.pdf).

## Displaying Pressure

Let's begin by measuring and displaying pressure. Copy and paste the code from below into your Arduino IDE. Verify and upload the program onto your xSystem.

  > **NOTE:** Your IP01 USB module has two switches. Be sure they are set to "B" and "DCE." The xChip will not be able to receive code if it is in any other configuration.

```Arduino
//////////////////////////////////////////////////////////////
// This code reads Pressure and displays the data on the OLED
// Written by J. Singh
//////////////////////////////////////////////////////////////

#include <xCore.h>                //This library allows us to use the CW01 processor
#include <xOD01.h>                //This library allows us to use the OD01 screen
#include <xSW01.h>                //This library allows us to use the weather sensor

void setup() {
  // This setup code will prepare our xSystem for use. It will only run once.

  Wire.begin(2,14);               //Start I2C communication with the xSystem
  OLED.begin();                   //Turn on the OLED Screen
  SW01.begin();                   //Turn on the SW01 sensor

  OD01.set2X();                   //Set the font size to big
  OD01.println("===========");    
  OD01.println(" Pressure  ");    //Print opening message on OLED Screen
  OD01.println("===========");

  delay(5000);                    //Give SW01 sensor five seconds to normalize before starting loop

}

void loop() {
  // This is the body of the code. It will repeat indefinitely.

  OD01.clear();                   //Clear the OLED display
  float pressure = 0;             //declare pressure variable and initialize as zero
  SW01.poll();                    //Tell the SW01 sensor to read and store data
  pressure = SW01.getPressure();  //set pressure variable equal to the current pressure reading
  OD01.println("Pressure:");
  OD01.print(pressure);           //display the pressure on the OLED screen
  OD01.println(" Pa");

  delay(2000);                    //pause for two seconds before displaying new reading


}
```

  Just like in Lab 2, you will see the "Title Screen" display for five seconds, and then the real-time pressure reading will print to the OLED screen repeatedly.

### Unit Conversion

  In theory, our xSystem should be working and displaying the data correctly on the OLED screen. However, you may notice a problem with the display: the "Pa" following our pressure number is cut off. How can we fix this problem?
  
  ![Running the first program. The pressure units run off the right side of the OLED screen!](tutorial-images/lab-3-display-overrun.jpg)

  We want to keep the pressure value and the unit on the same line, and we want to keep the space between the number and the unit so that it is easy to read. In this case, a good solution would be to change our units. The goal here is to reduce the amount of room on the screen our pressure value takes up. Additionally, converting to a larger unit will give us a value that has less change from reading to reading. 1 hPa (hectoPascal) is equal to 100 Pa (Pascal), so converting our value to an hPa value will make it smaller.

  Try making this unit conversion yourself by changing the "Pa" to "hPa" and dividing the pressure variable by 100. The `void loop(){}` in your code should now look something like this:

```Arduino
void loop() {
  // This is the body of the code. It will repeat indefinitely.

  OD01.clear();                   //Clear the OLED display
  float pressure = 0;             //declare pressure variable and initialize as zero
  SW01.poll();                    //Tell the SW01 sensor to read and store data
  pressure = (SW01.getPressure()/100);  //set pressure variable equal to the current pressure reading divided by 100
  OD01.println("Pressure:");
  OD01.print(pressure);           //display the pressure on the OLED screen
  OD01.println(" hPa");

  delay(2000);                    //pause for two seconds before displaying new reading
}
```

Verify the code and remedy any errors before uploading to your xSystem. The display should now look much better.

>**FUN FACT:** Standard air pressure at sea level is 1013.25 hPa. How close to that number is your pressure value?

## Adding in Altitude

Awesome! We can now read our air pressure, so let's try reading something else--altitude. Go ahead and replace your *entire* code with the following:

```Arduino
/////////////////////////////////////////////////////
// This code displays altitude on the OLED screen
// Written by J. Singh
/////////////////////////////////////////////////////

#include <xCore.h>                //This library allows us to use the CW01 processor
#include <xOD01.h>                //This library allows us to use the OD01 screen
#include <xSW01.h>                //This library allows us to use the weather sensor

void setup() {
  // This setup code will prepare our xSystem for use. It will only run once.

  Wire.begin(2,14);               //Start I2C communication with the xSystem
  OLED.begin();                   //Turn on the OLED Screen
  SW01.begin();                   //Turn on the SW01 sensor

  OD01.set2X();
  OD01.println("===========");    
  OD01.println(" Altitude  ");    //print opening message on OLED Screen
  OD01.println("===========");



  delay(5000);                    //allow SW01 sensor to normalize before starting loop
  OD01.clear();
}

void loop() {
  // This is the body of the code. It will repeat indefinitely.

  OD01.clear();


 //Display Altitude
  float altitude1 = 0;              //declare altitude variable and initialize as zero
  float altitude2 = 0;              //declare second altitude variable for tracking change
  SW01.poll();                      //Tell the SW01 sensor to read and store data
  altitude1 = (SW01.getAltitude()); //set pressure variable equal to the current altitude reading
  delay(500);
  SW01.poll();                      //repeat for second variable
  altitude2 = (SW01.getAltitude());

  float diff= abs(altitude2 - altitude1);   //track change over short period of time

   if(diff>1){                              //if reading spikes very quickly, someone is probably blowing on the sensor
    OD01.println("Altitude");
    OD01.print(altitude2);
    OD01.println(" m");
    OD01.println("It's windy!");
  }
  else{
    OD01.println("Altitude");
    OD01.print(altitude2);
    OD01.println(" m");
  }



  delay(1000);                    //pause for one second then repeat

}
```

Verify the code and remedy any errors before uploading to your xSystem. We should now have our OLED telling us how many meters above sea level it currently is.

When we were introduced to the SW01 xChip, we were told that it was just a humidity, pressure, and temperature sensor. So how does it know altitude? As it turns out, altitude is related to air pressure--the higher the air pressure, the lower the altitude. The SW01 uses this relation to calculate the altitude using a method in its library. Read the [Deeper Understanding](xhip-lab-3#deeper-understanding) section at the end of this lab to learn more!

To prove that the altitude is just calculated from the pressure sensor, let's try something fun. Blow air onto the SW01 xChip and see what happens on the display!

What you see is accomplished using an if/else logic statement that you learned about in [Lab 2](xchip-lab-2).

### Taking a Moving Average

You probably noticed that the readings we get from sensor change a little bit each time they are displayed. This is natural, since the air pressure can quickly change due to many factors, including your own breathing if you are close to the sensor. But if someone asked you, "Hey, what is our altitude right now?" what number would you give them? A moving average can be a helpful way for us to give them a more accurate answer. This means we will take an average altitude value that continually gets more accurate with more data points we collect. Don't worry too much about how exactly this works for now.

Replace all of your code with the following. Verify the code and remedy any errors before uploading to your xSystem.

```Arduino
/////////////////////////////////////////////////////
// This code displays altitude and its moving average
// Written by J. Singh
/////////////////////////////////////////////////////

#include <xCore.h>                //This library allows us to use the CW01 processor
#include <xOD01.h>                //This library allows us to use the OD01 screen
#include <xSW01.h>                //This library allows us to use the weather sensor

void setup() {
  // This setup code will prepare our xSystem for use. It will only run once.

  Wire.begin(2,14);               //Start I2C communication with the xSystem
  OLED.begin();                   //Turn on the OLED Screen
  SW01.begin();                   //Turn on the SW01 sensor

  OD01.set2X();                   //Set big font size
  OD01.println("===========");    
  OD01.println("AvgAltitude");    //print opening message on OLED Screen
  OD01.println("===========");



  delay(5000);                    //allow SW01 sensor to normalize before starting loop
  OD01.clear();
}

void loop() {
  // This is the body of the code. It will repeat indefinitely.



  //create a for loop to take a moving average
  int counter;

  for (counter=1; counter>0; counter++){
  OD01.clear();
  float sum;
  float avg_alt;


  float altitude = 0;             //declare altitude variable and initialize as zero
  SW01.poll();                    //Tell the SW01 sensor to read and store data
  altitude = (SW01.getAltitude());  //set pressure variable equal to the current altitude reading
  avg_alt = (altitude + sum)/counter;
  OD01.print("Count: ");        //display amount of data points taken
  OD01.println(counter);
  OD01.print("Alt ");           //display the pressure on the OLED screen
  OD01.print(altitude);
  OD01.println(" m");
  OD01.print("Avg ");           //display the moving average
  OD01.print(avg_alt);
  OD01.println(" m");
  sum = sum + altitude;

  delay(2000);                    //pause for two seconds
  }


}
```

Now our OLED will tell us how many data points it has collected ("Count"), the current altitude (Alt), and the average value (Avg). You can use the Avg value as the accurate altitude!

For the rest of this lab, we will revert to the original method of displaying only the current altitude.

## Combining the Readings


What if we want our OLED to display altitude *and* pressure simultaneously? Try to think of how you would change your code to do this before moving on.

Replace your entire code with the following. Verify the code and remedy any errors before uploading to your xSystem.

```Arduino
//////////////////////////////////////////////
// This code displays Pressure and Altitude
// Written by J. Singh
/////////////////////////////////////////////

#include <xCore.h>                //This library allows us to use the CW01 processor
#include <xOD01.h>                //This library allows us to use the OD01 screen
#include <xSW01.h>                //This library allows us to use the weather sensor

void setup() {
  // This setup code will prepare our xSystem for use. It will only run once.

  Wire.begin(2,14);               //Start I2C communication with the xSystem
  OLED.begin();                   //Turn on the OLED Screen
  SW01.begin();                   //Turn on the SW01 sensor

  OD01.set2X();
  OD01.println("===========");    
  OD01.println("  Weather  ");    //print opening message on OLED Screen
  OD01.println("===========");

  delay(5000);                    //allow SW01 sensor to normalize before starting loop
}

void loop() {
  // This is the body of the code. It will repeat indefinitely.

  //Display Pressure
  OD01.clear();                         //Clear the OLED display
  float pressure = 0;                   //declare pressure variable and initialize as zero
  SW01.poll();                          //Tell the SW01 sensor to read and store data
  pressure = (SW01.getPressure()/100);  //set pressure variable equal to the current pressure and convert to hPa
  OD01.println("Pressure:");
  OD01.print(pressure);                 //display the pressure on the OLED screen
  OD01.println(" hPa");
  delay(2000);                    //pause for two seconds before displaying new reading


 //Display Altitude
  OD01.clear();                   //Clear the OLED display
  float altitude = 0;             //declare altitude variable and initialize as zero
  SW01.poll();                    //Tell the SW01 sensor to read and store data
  altitude = (SW01.getAltitude());  //set altitude variable equal to the current altitude reading
  OD01.println("Altitude:");
  OD01.print(altitude);           //display the altitude on the OLED screen
  OD01.println(" m");
  OD01.println("Above Sea");
  delay(2000);                    //pause for two seconds

}

```
Nice! Our OLED should now be alternating between the current pressure and altitude. Now that we've gotten familiar with the SW01 xChip and learned some new ways we can use data, let's move on to [Lab 4](xchip-lab-4).

# Deeper Understanding

### How an Altimeter Works

An altimeter is any device that can measure height above a reference point (sea level is the common reference for measuring altitude). That means that the SW01 xChip is technically an altimeter. The most common means by which altimeters calculate altitude is pressure measurement, although some actually use GPS, sonar, or radar. For the pressure measurement method, an altimeter is usually calibrated in the following way:

`Altitude = C * T * log(Sea Level Pressure/Current Pressure)`

In this equation, C is a calibration constant, T is absolute temperature, and log is the log base 10 function.

If we want to see exactly how the SW01 gives us our values, we can look into the SW01 library. A library is essentially a set of code that tells our program exactly how to execute shortcut functions such as getAltitude(). We will learn more about libraries in later labs.

```Arduino
float xSW01::getAltitude(void){
	float atmospheric = pressure / 100.0F;
	altitude = 44330.0 * (1.0 - pow(atmospheric / 1013.25, 0.1903));
    return altitude;

```
The code above is what our SL01 xChip uses to give us meters above sea level.

### For Loops

Another key component of programming in any coding language is the use of conditional loops. Conditional loops are pieces of code that repeat for a certain amount of time based on a condition. These pieces of code are very useful to us when making repetitive calculations or controlling a system. Let's look at the "for" loop, one of the most common conditional loops in programming and the fundamental tool behind our moving average code.

`for(initialized variable; condition; increment){instructions}`

This loop essentially sets a timer for how long it is going to run.

* "initialized variable" may be something like `int counter = 0`. This means the loop declares a variable that will continuously be evaluated as the "condition."
* "condition" may be something like `counter<50`. This means the for loop will run as long as this condition is true.
* "increment" creates a change in the initialized variable after running the loop. Often you will see something like `counter++` which adds 1 to the value of `counter` after each iteration.
