# Table of Contents
- [Overview](#overview)
  * [Team](#team)
  * [Client](#client)
  * [Supervisor](#supervisor)
  * [Project Gantt Chart](#project-gantt-chart)
- [Client Meetings | Minutes](#client-meetings--minutes)
  * [01.05.19 | Introduction to the client, Miguel Hernandez, representing MF Technologies](#010519--introduction-to-the-client-miguel-hernandez-representing-mf-technologies)
    + [Participants](#participants)
    + [Project aims](#project-aims)
    + [Drawbacks](#drawbacks)
    + [Potential options](#potential-options)
    + [Discussion Notes](#discussion-notes)
    + [Action Items](#action-items)
  * [03.05.19 | Discuss three potential project options](#030519--discuss-three-potential-project-options)
    + [Participants](#participants-1)
    + [1. Raspberry Pi with Intel Movidius Neural Compute Stick](#1-raspberry-pi-with-intel-movidius-neural-compute-stick)
      - [Background](#background)
      - [Pros](#pros)
      - [Cons](#cons)
    + [2. Cheap, Wi-Fi enabled MCU (ESP32?) or RPi Zero with a LCD screen](#2-cheap-wi-fi-enabled-mcu-esp32-or-rpi-zero-with-a-lcd-screen)
      - [Background](#background-1)
      - [Pros](#pros-1)
      - [Cons](#cons-1)
    + [3. Cheap, Wi-Fi enabled Microcontroller with Smartphone App](#3-cheap-wi-fi-enabled-microcontroller-with-smartphone-app)
      - [Pros](#pros-2)
      - [Cons](#cons-2)
    + [Feedback](#feedback)
    + [Action Items](#action-items-1)
  * [03.06.19](#030619)
    + [Participants](#participants-2)
    + [Progress](#progress)
    + [Miguel's Proposals and Requests](#miguels-proposals-and-requests)
    + [Important Dates](#important-dates)
    + [Action Items](#action-items-2)
  * [07.06.19](#070619)
    + [Participants](#participants-3)
    + [Signal Processing](#signal-processing)
      - [Miguel’s Suggestions](#miguels-suggestions)
    + [Discussion Notes](#discussion-notes-1)
    + [Action Items](#action-items-3)
      - [Omar and Gasim](#omar-and-gasim)
      - [Dayan](#dayan)
      - [Prithvi](#prithvi)
      - [Anuja](#anuja)
      - [Yasmin](#yasmin)
- [Supervisor Meeting | Minutes](#supervisor-meeting--minutes)
  * [07.05.19](#070519)
    + [Participants](#participants-4)
    + [Discussion Notes](#discussion-notes-2)
    + [Action Items](#action-items-4)



***



# Overview

Meetings were used over the course of the project to discuss project requirements and overall progress, make decisions and allocate tasks to each team member. Throughout the project, meetings were held as a team, with MF Technologies (the client) and with Tim Constandinou (the academic supervisor).


## Team

The whole team worked together in one place every day, allowing easy communication with each other on a very regular basis. Since each team member was working on a different aspect of the project, meeting regularly was important to ensure everyone was up to date on project progress, so that appropriate goals could be set. Formal meetings were held at least once a week, and after any client or supervisor meeting to debrief and set action items following the advice of the client or academic supervisor.

In addition to meetings, a Facebook group was formed to allow communication between team members, a shared Google Drive folder was used to facilitate document collaboration, and a shared GitHub repository was used to organise code.


## Client

The team met with the client from MF Technologies around once a fortnight to give progress updates, gather requirements and ask for technical advice. The first meeting was held in person, and all subsequent meetings were held over a video call platform. Away from meetings, regular contact was made over email.

A summary of each client meeting is as follows, see minutes for further detail:

- 01.05.19 - Introduction to MF Technology and project requirement gathering 
- 03.05.19 - Verify requirements and discuss initial ideas 
- 03.06.19 - Discuss progress and troubleshoot machine learning algorithm 
- 07.06.19 - Refine sensor processing firmware and discuss leaflet and poster for hackbooth 
- 12.06.19 - Demonstrate device before hackbooth 
- 26.06.19 - Handover project 


## Supervisor

A meeting was held with the supervisor on 07.05.19 to discuss project requirements and ask for advice about completing each aspect of the project. Due to logistic reasons, no further meetings were held but contact was maintained over email to obtain feedback about our hackbooth material.


## Project Gantt Chart

|                                **Task / Week**                               | **29.04.2019** | **06.05.2019** | **13.05.2019** | **20.05.2019** | **27.05.2019** | **03.06.2019** | **10.06.2019** | **17.06.2019** | **24.06.2019** |
|:------------------------------------------------------------------------:|:----------:|:----------:|:----------:|:----------:|:----------:|:----------:|:----------:|:----------:|:----------:|
| **Firmware & Hardware**                                                      |            |            |            |            |            |            |            |            |            |
| Research and order sensor breakout boards and measurement probes         | ////////// |            |            |            |            |            |            |            |            |
| Test sensors                                                             |            | ////////// | ////////// |            |            |            |            |            |            |
| Design custom PCB hat using raw chips and passive components             |            |            |            | ////////// | ////////// |            |            |            |            |
| Order custom PCB                                                         |            |            |            |            | ////////// |            |            |            |            |
| Develop digital filtering algorithms for each sensor signals             |            |            | ////////// | ////////// | ////////// | ////////// |            |            |            |
| Develop algorithms for obtaining heart rate, SpO2, respiration and pulse |            |            | ////////// | ////////// | ////////// | ////////// |            |            |            |
| Solder custom PCB                                                        |            |            |            |            |            | ////////// |            |            |            |
| Integrate sensors with PCB using 3.5mm jacks                             |            |            |            |            |            | ////////// |            |            |            |
| Verify and refine signal clarity and streaming latency                   |            |            |            |            |            |            | ////////// |            |            |
| Integrate sensor data with machine learning algorithm                    |            |            |            |            |            |            | ////////// |            |            |
| Develop bedside GUI mockup                                               |            |            |            |            |            |            | ////////// |            |            |
| Develop Tkinter GUI to display data using matplotlib                     |            |            |            |            |            |            | ////////// | ////////// |            |
| Integrate data with bedside GUI                                          |            |            |            |            |            |            |            | ////////// |            |
| **Machine Learning**                                                         |            |            |            |            |            |            |            |            |            |
| Research existing methods of AF detection                                | ////////// |            |            |            |            |            |            |            |            |
| Find datasets comparable to the sensor data to train model               | ////////// |            |            |            |            |            |            |            |            |
| Build shallow resnet model to detect AF                                  |            | ////////// | ////////// | ////////// | ////////// |            |            |            |            |
| Use data wrangling to standardise dataset to train and test the model    |            |            |            | ////////// | ////////// | ////////// |            |            |            |
| Serve model online using an azure container instance                     |            |            |            |            |            | ////////// | ////////// |            |            |
| Integrate model onto python script and run using compute stick           |            |            |            |            |            |            |            | ////////// |            |
| Test with random samples of AF and non-AF including sensor data          |            |            |            |            |            |            |            | ////////// | ////////// |
| **Database**                                                                 |            |            |            |            |            |            |            |            |            |
| Configure database                                                       | ////////// |            |            |            |            |            |            |            |            |
| Push processed sensor data to database                                   |            |            |            |            |            | ////////// | ////////// |            |            |
| Push critical event alerts to database                                   |            |            |            |            |            |            | ////////// |            |            |
| Allow user configuration of database through webapp                      |            |            |            |            |            |            |            |            |            |
| Pull sensor data to webapp                                               |            |            |            |            |            | ////////// |            |            |            |
| Pull patient data to GUI                                                 |            |            |            |            |            |            |            | ////////// |            |
| Webapp                                                                   |            |            |            |            |            |            |            |            |            |
| Produce functional webapp mockup                                         |            | ////////// |            |            |            |            |            |            |            |
| Program webapp in HTML/CSS/JavaScript according to mockup                |            |            | ////////// | ////////// |            |            |            |            |            |
| Implement and graphing functionality for live feed and history           |            |            |            | ////////// | ////////// |            |            |            |            |
| Implement login functionality with database                              |            |            |            |            |            | ////////// |            |            |            |
| Configure critical event alerts                                          |            |            |            |            |            |            |            | ////////// |            |
| **Hackbooth**                                                                |            |            |            |            |            |            |            |            |            |
| Design and print leaflet                                                 |            |            |            |            |            |            |            | ////////// |            |
| Design and print poster                                                  |            |            |            |            |            |            |            | ////////// |            |
| Laser cut keychains                                                      |            |            |            |            |            |            |            |            | ////////// |
| Produce slideshow                                                        |            |            |            |            |            |            |            |            | ////////// |
| Prepare pitch                                                            |            |            |            |            |            |            |            |            | ////////// |
| **Production**                                                               |            |            |            |            |            |            |            |            |            |
| Design 3D printed case                                                   |            |            |            |            |            |            | ////////// | ////////// |            |
| Print case                                                               |            |            |            |            |            |            |            | ////////// |            |
| Laser cut case branding                                                  |            |            |            |            |            |            |            |            | ////////// |
| Assemble and fully test device                                           |            |            |            |            |            |            |            | ////////// | ////////// |


***



# Client Meetings | Minutes


## 01.05.19 | Introduction to the client, Miguel Hernandez, representing MF Technologies


### Participants

Anuja G., Dayan G., Ed, Gasim G., Miguel H., Omar M., Prithvi M., Yasmin B.


### Project aims

- Produce an IoT Raspberry Pi HAT allowing doctors to remotely monitor vital signs of acutely-ill patients 
- Must measure ECG, PPG and temperature, and derive SpO2, respiration, pulse and blood pressure from these signals 
- Use machine learning algorithms to predict a critical event 
- A doctor at a nearby hospital should be able to access a patient’s data via the cloud 
- Timeline of patient history should be available 
- Data analytics platform for healthcare to monitor people with chronic diseases outside hospital 
- Make sensor data accurate enough for medical certification 
- Low-cost to enable widespread use in developing countries where hospital care may not be widely available 
- PCB preferred for HAT but breadboard with attractive casing will suffice due to short time frame 


### Drawbacks

- Slow 
- Expensive 
- Poor resolution 
- No cloud capability, and not a complete product with all sensors and display 


### Potential options

- Have an expensive platform that is able to process the information locally 
- Have a cheap microcontroller that sends the raw data to be processed in a remote location 
- Connect to a smart phone to relieve the reliance on Wi-Fi connectivity  
- Connect a GPU to run machine learning/heavy processing 


### Discussion Notes

- Comparable Raspberry Pi HAT already exists - HealthyPi
- Want to build on HealthyPi, making it faster, more reliable and cheaper
- Miguel's availability is Friday mornings for Skype meetings


### Action Items

- Research HealthyPi and its circuitry, and look for comparable but cheaper sensor and chip options 
- Figure out how to run machine learning algorithm external to the Pi 
- Come up with high level options for overall project and discuss on Friday



## 03.05.19 | Discuss three potential project options


### Participants

Anuja G., Dayan G., Gasim G., Miguel H., Omar M., Prithvi M., Yasmin B.


### 1. Raspberry Pi with Intel Movidius Neural Compute Stick


#### Background

Taking and processing all raw data locally. Detecting arrhythmia and conditions using a Raspberry Pi with an Intel Compute Stick and alerting patients and doctors at a nearby hospital. 


#### Pros

- Abnormalities are detected in real time 
- Patients alerted of abnormalities irrespective of internet connection 
- Stand alone device 
- No additional processing costs. 
- Less online set up  


#### Cons

- More expensive device (USB is £70-90) 
- Less portable as it needs a built in power supply or mains connection 


### 2. Cheap, Wi-Fi enabled MCU (ESP32?) or RPi Zero with a LCD screen


#### Background

Detects and displays vital signs (ECG, PPG, temperature and respiration) but does not locally process information to detect abnormalities. It will send the raw data to an external server, which then could be processed or monitored in real time. In this case a doctor in a hospital would be able to access a live feed to monitor the patient’s data. The device could also send data at intervals which could be stored for the doctor to access at a future time. This idea is based on an existing project.


#### Pros

- Still provides real time ECG, PPG, temperature and respiration data to patients and remote doctors 
- Lower device cost (relative to option 1 ~£70-90 saved) as it mitigates additional computation hardware and a Raspberry Pi 
- Low power consumption, improving portability 


#### Cons

- Requires a stable Wi-Fi connection for real time alerts 
- Doesn’t perform real time analysis to detect abnormalities locally 
- Cloud computing costs 


### 3. Cheap, Wi-Fi enabled Microcontroller with Smartphone App


#### Pros

- Even lower device cost (relative to option 1 ~£70-90 saved) as it mitigates additional computation hardware, Raspberry Pi and LCD 
- Lower power consumption, further improving portability 
- Access data from wherever 
- Option to use the phone’s built in mobile network connection so doesn’t necessarily require its own stable internet connection 


#### Cons

- Doesn’t perform real time analysis to detect abnormalities locally 
- Requires a smartphone or web app for monitoring  
- Processing to detect abnormalities may not be possible on a smartphone 

Note: options 2 and 3 could be combined, giving people one of the options depending on if they have a smartphone


### Feedback

- Option 1 is preferred, but can be combined with option 2 to give an optional screen 
- Assume internet connectivity is a given 
- Store patient history in cloud based database 


### Action Items

- Research and order components and sensors 
- Start producing mockups for webapp 
- Research methods of deriving additional signals



## 03.06.19


### Participants

Anuja G., Dayan G., Miguel H., Omar M., Prithvi M., Yasmin B.


### Progress

- Webapp completed 
- All sensors tested and working, need to improve filtering algorithms 
- Now implementing PCB 
- LCD GUI designed, will implement with real data over then next few days 
- Case about to be 3D printed 
- ML model running into problems because of newness of compute stick; not much support available online 
- Miguel will help on this in meeting on Fri 7th


### Miguel's Proposals and Requests

- Miguel proposes AF modelling algorithm, wants us to classify AF specifically, not several types of arrhythmia
- For documentation, Miguel wants us to produce a formal report
- Miguel will provide us papers to help with respiration derivation and filtering
- Send Miguel progress slides showing the current project state
- Start producing poster and leaflet for hackbooth


### Important Dates

- June 13th Hackbooth - meet on either 10th or 12th 
- June 27th Documentation deadline - meet on 26th 


### Action Items

- Implement respiration derivation and filtering algorithms proposed by Miguel 
- Improve ML algorithm 
- Start designing poster and leaflet 
- Send progress slides 
- Solder and test PCB 
- 3D print case for unit



## 07.06.19


### Participants

Gasim G., Miguel H., Omar M., Prithvi M., Yasmin B.


### Signal Processing

Running into problems with ECG filtering and SpO2 / respiration derivation


#### Miguel’s Suggestions

- ECG: look into cubic interpolation and R2R intervals 
- SPo2: We have IR and red waveforms - Apply a moving average filter (moving window of 50 values), Median Filter or Stafiscy galoscy filter 


### Discussion Notes

- Prithvi, send phone numbers and names
- Miguel's Leaflet feedback: really good overall, however the average cost of a monitor, currently stated to be $35,000, is way too high. Miguel suggests the figure be revised to $10,000.
- Make configurable data storage - database should be simple to modify
- Someone sleep with with the device on to see how it reacts / if it is accurate enough


### Action Items


#### Omar and Gasim

- Change the pipes 
- Split up animations or introduce timeout 
- Pull and get aren’t linked 


#### Dayan

- Case - make holes perfect 
- Website 
- It’s too slow when it opens
- Start displaying as your pulling
- Fix the sizing of the header


#### Prithvi

- Hosting locally 
- Azure 


#### Anuja

- Poster design 


#### Yasmin

- Help Anuja 
- Solder last few things 
- Bill of materials



***



# Supervisor Meeting | Minutes


## 07.05.19


### Participants

Anuja G., Dayan G., Gasim G., Omar M., Prithvi M., Tim C., Yasmin B.


### Discussion Notes

Progress update Sensors ordered - ECG and respiration, PPG and temperature
Physionet - contains open source ECG data to train / test machine learning algorithms
Discuss lead time to produce PCB- should be possible in this time frame but still unlikely
Ask if there are sensors available from the university - have to research and buy from our budget
Ask how to get reimbursed for components bought privately


### Action Items

- Look into Physionet 
- Wait for and test sensors 
- Look into algorithms for deriving other signals 
- Start producing webapp in the meantime whilst waiting for sensors 