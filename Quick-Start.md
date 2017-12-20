# So, You Just Got a ThinSat Kit...

Welcome to the ThinSat Program! If you're new to the program, chances are you're staring at a box full of electronics and wondering, "How do I get this all working?"

![](startup-guide-images/ThinSat-kit-unboxing.gif)

Have no fear, we'll get you up and running in no time.

# Four Steps to Get Started

This guide will walk you through four basic steps to get you up and running. By the end of this guide, you will be on the Data Dashboard watching your sensor data updating live!

1. **Set up your computer and get the configuration tools**

   You will need a Windows based computer (or a Windows virtual machine).

    [Jump to Section 1: Computer Setup](#section-1-computer-setup)

2. **Flash the xChips in your ThinSat Kit using FlashTool**

   We will use the Windows machine we set up in the previous section. This update only needs to be done once and then the kits are good for the rest of the ThinSat Program (unless you are doing more advanced things, which we will discuss elsewhere).

    [Jump to Section 2: Connect your xChips to the Internet](#xchip-setup)

3. **Configure your xChips to connect to the internet**

   You can configure your xChips with any Wi-Fi enabled device. Use your cell phone, a tablet, or any computer.

    [Jump to Section 3: xChip Configuration](internet/ThinSat-Internet-Requirements.md)

4. **Log on to the Data Dashboard and see your data**

   After the xChips in your ThinSat Kit have been updated, they'll start sending data! This section will walk you through the basics of the Data Dashboard.

    [Jump to Section 4: Data Dashboard](#data-dashboard)

***

# Section 1: Computer Setup

Before beginning check the [ThinSat Internet Requirements Guide](internet\ThinSat-Internet-Requirements.md) and work with your IT department to ensure you will not have issues.

The tools needed to program the xChips for use with the ThinSat Data Dashboard are only available on Windows, so you will need a Windows computer or Windows virtual machine. We recommend teachers have at least one machine that has all the setup tools and drivers.

Follow the [Downloads and Drivers Guide](configuration-tools) to get your computer prepared for the next steps.

[Back to Table of Contents](#four-steps-to-get-started)

***

# Section 2: xChip Setup

This section will load the new firmware onto all the xChips Wi-Fi and Radio modules. You will need the computer we setup in the previous section and an assortment of xChips. Let's open the kit!

Inside the box you should see bundles of chips, each in their own bag.

![](startup-guide-images/ThinSat-kit-contents.jpg)

## What do you need to get started?

For each chipset you intend to setup you will need:
1. 1 IP01 xChip- USB module
2. 1 CW01 xChip- WiFi module and processor
3. 1 OD01 xChip- OLED display module
4. 2 connector pieces

## How to Assemble Your xChips

The XinaBox system is very easy to assemble. Simply click a connector onto one of the xChips and then click another chip onto it.

![](startup-guide-images/assemble-xchips.gif)

> When you are connecting and disconnecting the chips, it may require more force than you expect. To prevent damage, hold the chips along the sides as shown below. Do not pull from components.

![How to Hold](tutorial-images/edge-hold.JPG)

The only rule is that the xChips all have to be facing "up." See the pictures below for alignment reference.

| Configuration | Comment|
|---------|----------|
|![Correct alignment](tutorial-images/correct-alignment.JPG)| **Correct alignment.** Slots are aligned and both chips are face up.|
|![Incorrect alignment](tutorial-images/incorrect-alignment.JPG)| **Incorrect:** Connector slots are misaligned|
|![Upside down chip](tutorial-images/upsidedown-alignment.JPG)|**Incorrect:** xChip is upside down. Be careful, because the slots are aligned and will connect!|

As long as you follow the rules above, xChips can be clicked together any way the edge connecters line up. Look at the different ways you can assemble the IP01 USB Module and the CW01 Wi-Fi Module:

![](startup-guide-images/valid-assemblies.jpg)

 Your assembly should look something like this.

![](startup-guide-images/programming-assembly.jpg)

The first time we power the xChips, you won't see anything on the screen happening because they don't have any firmware.


## Flashing your xChips

Now that your xChips are together, we will use the assembly we just made and the computer we setup in the in the last section. If you haven't done so already, follow the [Computer Setup Gude](#computer-setup) before moving on to the [FlashTool Tutorial](flashtool).

When you're done with that, come back here and we'll learn how to get them connected to the internet so you can start uploading data!

[Back to Table of Contents](#four-steps-to-get-started)

***


[Back to Table of Contents](#four-steps-to-get-started)

***

# Data Dashboard

Now that you've made it this far, you have connected to the [Space Data Dashboard](https://sdd1.nsldata.com)! Except, if you've been following this guide, there hasn't been any sensor data to record. That's no fun. Let's open some more packets from the ThinSat Kit so we can add some sensors and start using the Dashboard.

You will need the following xChips from your ThinSat Kit:

| Quantity | xChip | Description      |
|:--------:|-------|------------------|
| 1        | IP01  | USB Adapter      |
| 1        | CW01  | Wi-Fi Module     |
| 1        | OD01  | Display Module   |
| 1        | SL01  | Light Sensor     |
| 1        | SW01  | Weather Sensor   |
| 5        | ----  | Connector Pieces |


Grab an SW01 Light Sensor Module and an SW01 Weather Sensor module from your ThinSat Kit. Click these on to the assembly you used in the [last section](#connect-your-xchips-to-the-internet). When you're done, it should look something like this:

![](startup-guide-images/data-dashboard-assembly.jpg)

## Using the Space Data Dashboard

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
