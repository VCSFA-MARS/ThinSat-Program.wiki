# So, you just got a ThinSat Kit...

Welcome to the ThinSat Program! If you're new to the program, chances are you're staring at a box full of electronics and wondering, "How do I get this all working?"

![](startup-guide-images/ThinSat-kit-unboxing.gif)

Have no fear, we'll get you up and running in no time.

# Four Steps to Get Started

This guide will walk you through four basic steps to getting up and running. By the end of this guide, you will be on the Data Dashboard watching your sensor data updating live!

1. **Set up your computer and get the configuration tools**

   In this section we will install some drivers and download a few programs. You will need a Windows based computer (or a Windows virtual machine).
    
    [Jump to Section 1: Computer Setup](#computer-setup)
   
2. **Update the xChips in your ThinSat Kit with the latest firmware**

   We will use the Windows machine we set up in the previous section. This update only needs to be done once and then the kits are good for the rest of the ThinSat Program (unless you are doing more advanced things, which we will discuss elsewhere).

    [Jump to Section 2: xChip Setup](#xchip-setup)

3. **Configure your xChips to connect to the internet**

   You can configure your xChips with any Wi-Fi enabled device. Use your cell phone, a tablet, or any computer.

    [Jump to Section 3: xChip Configuration](#xchip-configuration)

4. **Log on to the Data Dashboard and see your data**

   After the xChips in your ThinSat Kit have been updated, they'll start sending data! This section will walk you through the basics of the Data Dashboard.

    [Jump to Section 4: Data Dashboard](#data-dashboard)
    
***

# Computer Setup

The tools needed to program the xChips for use with the ThinSat Data Dashboard are only available on Windows, so you will need a Windows computer or Windows virtual machine. We recommend teachers have one machine that has all the setup tools and drivers.

For this section you only need a Windows computer and an internet connection. You don't even have to open the ThinSat Program Kit!

Follow the [Downloads and Drivers Guide](configuration-tools) to get your computer prepared for the next steps.

[Back to Table of Contents](#four-steps-to-get-started)

***

# xChip Setup

This section will load the new firmware onto all the xChips Wi-Fi and Radio modules. You will need the computer we setup in the previous section and an assortment of xChips. Let's open the kit!

Inside the box you should see bundles of chips, each in their own bag. 

![](startup-guide-images/ThinSat-kit-contents.jpg)

## What do you need to get started?

| Bundle Label | Needed? | 
---------------|:-------:|
| CW01         | **YES** |
| IP01 (x2)    | **YES** |
| OD01         | no      |
| SW01         | no      |
| SL01         | no      |
| (mixed)      | **YES** |

Take the bundles listed above. You will find one bundle that is a mix of many different xChips. This is the Balloon WeatherSat Kit. Inside you will find CR03 Radio Modules and a CW01 Wi-Fi module. Remove these chips, and return the WeatherSat bundle to the box. Grab the bag of connectors and we're ready to put together our first xChips! 

Your desk should look something like this:

![](startup-guide-images/bundles-for-programming.jpg)

Open one of the IP01 bags, one of the OD01 bags, and one of the CW01 bags. You will also need connectors, so grab a few and let's get going.

![](startup-guide-images/parts-to-start.jpg)

## How to assemble your xChips

The XinaBox system is very easy to assemble. Simply click a connector onto one of the xChips and then click another chip onto it. The only rule is that the xChips all have to be facing "up." So how can you tell?

![](startup-guide-images/xchip-orientation.jpg )

Each xChip has a name (like CW01) printed on the top side of the chip. If you can read the names on all of your xChips, then they're all right-side-up!

As long as you follow the rule above, xChips can be clicked together any way the edge connecters line up. Look at the different ways you can assemble the IP01 USB Module and the CW01 Wi-Fi Module:

![](startup-guide-images/valid-assemblies.jpg)

## Assemble your first xChips 

Click together a CW01 Wi-Fi module and an IP01 USB Adapter. Try to hold the xChips by the edges whenever possible. The first few times you click the connectors on they may feel a little tight. 

![](startup-guide-images/assemble-xchips.gif)

Not bad, right? Now add an OD01 Display Module. This is the assembly we will use in the next tutorial. The first time we power the xChips, you won't see anything happening because they don't have any firmware. After we get them programmed, we will use the OD01 to confirm that everything worked!

![](startup-guide-images/programming-assembly.jpg)

Now that you know how the xChips go together, follow our [Firmware Upload tutorial](flashtool) to load the XinaBox firmware onto the CW01 Wi-Fi modules. It will use this assembly we just made and the computer we setup in the [previous section](#computer-setup). When you're done with that, come back here and we'll learn how to get them connected to the internet so you can start uploading data!

[Back to Table of Contents](#four-steps-to-get-started)

***

# xChip Configuration

In this section we're going to get your xChips connected to the internet so they can start sending data to the Data Dashboard. This process might seem complex at first, but it's really not bad. And once you have this working, your xChips will remember the configuration the next time you use them!

## What do we need

All you need to get going now are three things:

1. Wi-Fi Internet Hot Spot
2. Wi-Fi enabled device with a web browser
3. A CW01 Wi-Fi Module that you flashed in the [last section](#xchip-setup)

### Wi-Fi HotSpot Detials

You need a Wi-Fi internet connection that uses [WPA or WPA2 security](https://en.wikipedia.org/wiki/Wi-Fi_Protected_Access). That means you type in a password. If your internet hotspot pops up a webpage where you have to click "accept" then you're going to need to find another hotspot. 

A solution that works very well is to use a cell phone as a mobile hotspot. This is especially useful during the Balloon Missions, when you might have a "chase team" driving out to recover your balloon.

Whatever internet connection you use will need to have access to two sites:

| Website          | Ports                  |
|------------------|------------------------|
| mqtt.xinabox.cc  | tcp 1883               |
| link.xinabox.cc  | tcp & udp 8441-8443    |

If you are in a school, chances are there are firewalls setup that may limit access to these sites and ports. Follow **[this guide]** to use a computer to check your connectivity. If you are having difficulty, ask your IT department about getting access. They can look at our [[ThinSat Internet Requirements]] page for reference.

> **NOTE:** This can be a stumbling block when you are first getting started. If your internet connection isn't cooperating, we recommend [[using your cellphone hotspot]] to go through this process and complete the rest of the Quick Start Guide with that connection. Work with your IT department or contact your Leading Institution for help resolving internet connectivity issues.

### Wi-Fi Enabled Device Details

I know that "Wi-Fi Enabled Device" sounds fancy, but we're really just saying anything with a browser. Virtually any desktop, laptop, smartphone, or tablet should do the trick. For the Quick Start Guide, we will use the computer we setup back in [Section 1](#computer-setup).

## Configuring your CW01 for Internet Access

Ok, now that we read through the technical details, grab your computer and a CW01 that you flashed in the previous step and follow this [[Configure the CW01]] guide.  

Once you have your CW01 connected to the internet, you're ready to move on to the last step, which is using the Data Dashboard!

[Back to Table of Contents](#four-steps-to-get-started)

***

# Data Dashboard

Now that you've made it this far, you have actually sent data to the [Space Data Dashboard](https://sdd1.nsldata.com)! Except, if you've been following this guide, there hasn't been any sensor data to record. That's no fun. Let's open some more packets from the ThinSat Kit so we can add some sensors and start using the Dashboard.

Find the following xChips in your ThinSat Kit:

| Quantity | xChip | Description      |
|:--------:|-------|------------------|
| 1        | SL01  | Light Sensor     |
| 1        | SW01  | Weather Sensor   |
| 2        | ----  | Connector Pieces |

Add these to the assembly you used in the [last section](#xchip-configuration). When you're done, it should look something like this:

![](startup-guide-images/data-dashboard-assembly.jpg)

Once you have your xChips all clicked together, jump over to the [Space Data Dashboard Startup Guide](sdd-startup-guide) to learn the basics and view your data!



[Back to Table of Contents](#four-steps-to-get-started)

***

# All Done

Congratulations, you went from a box of bits and pieces to having a working XinaBox Kit streaming live data to the Space Data Dashboard! You and your students will be able to design and run experiments in the classroom and prepare for your first Balloon Mission.

Now that you've been through this Quick Start Guide, you have worked through all of the potential stumbling blocks. Let's review what we've learned:

1. Downloaded and installed the drivers needed for your computer to program the xChips
2. Flashed the CW01 xChip with the latest XinaBox firmware
3. Connected to your CW01 and configured it to use your Wi-Fi internet connection
4. Added your CW01 to the Space Data Dashboard
5. Plotted your live data on the Space Data Dashboard and downloaded your data

That's a lot of stuff! These skills will let you tackle nearly any issue you may encounter while running Phase 1 of the ThinSat Program. 

Thank you for participating in the ThinSat Program and good luck in your experiments!

[Back to the ThinSat Program Wiki Home](home)
