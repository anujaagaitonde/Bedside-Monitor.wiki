
## What you will need:

* Raspberry pi 3B/B+/A+
* 16gb+ Micro SD card
* Assembled Lifeline HAT
* Raspberry pi 7inch screen + screen ribbon cable
* 3D printed casing and Laser cut cover
* 4x m2.5 x 20
* 8x m3 x 6
* 2 x Female to Female cables
* Phillips head screwdriver
* Keyboard needed for Initialisation if using blank Micro-SD

## Assembly:

1. Insert 16gb+ Micro SD card into raspberry pi with Raspbian preinstalled (link to installing Raspbian onto Micro SD)
2. Attach screen ribbon cable to both screen and Raspberry Pi
3. Attach one end of each cable to 5V and GND male pins on raspberry pi screen respectively
4. Attach Lifeline HAT to Raspberry Pi using female connection socket
5. Attach the other ends of the 5V and GND cables to the 5V and GND Male pins of the Lifeline HAT
6. Secure the HAT, Raspberry Pi and Screen using the 4, m2.5 x 20 screws and the Phillips head screwdriver
7. Secure the screen cover and Raspberry Pi housing using 4, m3 x 6 screws and the Phillips head screwdriver
8. Secure the laser cut cover using the other 4, m3 x 6 screws
9. Attach Desired Sensors to their respective 3.5mm jack sockets


## Installing software onto blank Micro-SD:

1. Follow the Raspberry Pi instructions to install Raspbian onto the Micro-SD
2. For initialisation plug in a USB keyboard to the raspberry using the exposed USB port
3. Open a terminal shell on the raspberry pi and type the following command to clone this repository to your working directory: git clone https://github.com/anujaagaitonde/Bedside-Monitor.git
4. Navigate to the raspberry pi folder of the cloned repository using the following command: Cd Bedside-Monitor/picode
5. Run the setup script to install the required Libraries using the following command: Python3 setup.py
6. Reboot the device using the following command and the device should now run from boot: Sudo reboot



