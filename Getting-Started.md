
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
![Picture1](https://user-images.githubusercontent.com/47671038/60023757-5cebf200-968e-11e9-94fa-2553490ee404.png)
2. Attach screen ribbon cable to both screen and Raspberry Pi
![Picture2](https://user-images.githubusercontent.com/47671038/60023838-886edc80-968e-11e9-92f3-b3afd3a39971.png)
3. Attach one end of each cable to 5V and GND male pins on raspberry pi screen respectively
4. Attach Lifeline HAT to Raspberry Pi using female connection socket
![Picture4](https://user-images.githubusercontent.com/47671038/60023886-a3415100-968e-11e9-97a6-7b26edaad9e7.png)
5. Attach the other ends of the 5V and GND cables to the 5V and GND Male pins of the Lifeline HAT
![Picture5](https://user-images.githubusercontent.com/47671038/60023926-b6ecb780-968e-11e9-93dc-9410d5c206d8.png)
6. Secure the HAT, Raspberry Pi and Screen using the 4, m2.5 x 20 screws and the Phillips head screwd
river
![Picture6](https://user-images.githubusercontent.com/47671038/60023974-cd930e80-968e-11e9-97e0-5e5d70dbda66.png)
7. Secure the screen cover and Raspberry Pi housing using 4, m3 x 6 screws and the Phillips head screwdriver
![Picture7](https://user-images.githubusercontent.com/47671038/60024048-f6b39f00-968e-11e9-85f6-deb12730b9f4.png)
8. Secure the laser cut cover using the other 4, m3 x 6 screws
![Picture8](https://user-images.githubusercontent.com/47671038/60024089-10ed7d00-968f-11e9-8b48-8ac35c923ee3.png)
9. Attach Desired Sensors to their respective 3.5mm jack sockets


## Installing software onto blank Micro-SD:

1. Follow the Raspberry Pi instructions to install Raspbian onto the Micro-SD
2. For initialisation plug in a USB keyboard to the raspberry using the exposed USB port
3. Open a terminal shell on the raspberry pi and type the following command to clone this repository to your working directory: git clone https://github.com/anujaagaitonde/Bedside-Monitor.git
4. Navigate to the raspberry pi folder of the cloned repository using the following command: Cd Bedside-Monitor/picode
5. Run the setup script to install the required Libraries using the following command: Python3 setup.py
6. Reboot the device using the following command and the device should now run from boot: Sudo reboot



