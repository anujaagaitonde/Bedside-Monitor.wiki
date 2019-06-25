# Contents
* [What you will need](#What-you-will-need)
* [Assembly](#Assembly)
* [Installing software onto Raspberry Pi](#Installing-software-onto-Raspberry-Pi)



***



## What you will need

* Raspberry Pi 3B/B+/A+
* 16GB+ Micro SD card
* [Assembled Lifeline HAT](https://github.com/anujaagaitonde/Bedside-Monitor/tree/master/Hardware/Raspberry%20Pi%20Hat)
* Raspberry Pi 7-inch screen + screen ribbon cable
* 3D printed casing and laser cut cover
* 4x m2.5 x 20
* 8x m3 x 6
* 2 x female to female cables
* Phillips head screwdriver
* Keyboard needed for initialisation



## Assembly


### Step 1

Insert 16GB+ Micro SD card into Raspberry Pi with Raspbian pre-installed (link to installing Raspbian onto Micro SD)

![Picture1](https://user-images.githubusercontent.com/47671038/60024857-78f09300-9690-11e9-92f2-053b9bddc170.png)


### Step 2

Attach screen ribbon cable to both screen and Raspberry Pi

![Picture2](https://user-images.githubusercontent.com/47671038/60024862-7d1cb080-9690-11e9-9aa0-122951dcb19e.png)


### Step 3

Attach one end of each cable to 5V and GND male pins on Raspberry Pi screen respectively


### Step 4

Attach Lifeline HAT to Raspberry Pi using female connection socket

![Picture3](https://user-images.githubusercontent.com/47671038/60024873-8148ce00-9690-11e9-9f17-e78f594dd66f.png)


### Step 5

Attach the other ends of the 5V and GND cables to the 5V and GND male pins of the Lifeline HAT

![Picture5](https://user-images.githubusercontent.com/47671038/60024874-8148ce00-9690-11e9-9bc3-a5f63993f4a3.png)


### Step 6

Secure the HAT, Raspberry Pi and screen using the 4, m2.5 x 20 screws and the Phillips head screwd
river

![Picture6](https://user-images.githubusercontent.com/47671038/60024875-8148ce00-9690-11e9-982f-490de902b3b0.png)


### Step 7

Secure the screen cover and Raspberry Pi housing using 4, m3 x 6 screws and the Phillips head screwdriver

![Picture7](https://user-images.githubusercontent.com/47671038/60024876-8148ce00-9690-11e9-9272-906b450241c0.png)


### Step 8

Secure the laser cut cover using the other 4, m3 x 6 screws


### Step 9

Attach desired sensors to their respective 3.5mm jack sockets

![Picture8](https://user-images.githubusercontent.com/47671038/60024877-81e16480-9690-11e9-9413-fdce279c249c.png)

## Installing software onto Raspberry Pi

1. Follow the Raspberry Pi instructions to install Raspbian onto the Micro SD
2. For initialisation plug in a USB keyboard to the Raspberry Pi using the exposed USB port
3. Open a terminal shell on the Raspberry Pi and type the following command to clone this repository to your working directory: 

   `git clone https://github.com/anujaagaitonde/Bedsid-Monitor.git`

4. Navigate to the Raspberry Pi folder of the cloned repository using the following command: 

   `cd Bedside-Monitor/picode`

5. Run the setup script to install the required libraries using the following command: 

   `python3 setup.py`

6. Reboot the device using the following command and the device should now run from boot: 

   `sudo reboot`



