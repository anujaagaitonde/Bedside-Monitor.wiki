Contents

- [Overview](#overview)
- [Device](#device)
  * [Utility](#utility)
  * [Reliability](#reliability)
- [Web App](#web-app)
  * [Utility](#utility-1)
  * [Reliability](#reliability-1)
- [Database](#database)
- [Deep Learning Model](#deep-learning-model)



***



# Overview

After construction of the first prototype Lifeline monitor tests were carried out to verify whether it meets the project requirements. This page provides the information on the tests conducted, which evaluate the utility and reliability of the device, web-app, database and deep learning model.



***



# Device



## Utility


### ECG Signal

The ECG signal sampled at 300Hz and filtered using a 4th order real-time band-pass Butterworth filter with 0.5Hz and 40Hz cut off frequencies. Measurements were taken by the device using a 3 lead sparkfun ecg cable -electro pads to capture a resting patients ECG signal. All PQRST waveforms can be observed when the patient is sat still. The ECG signal is read and filtered in real time updating the graphic user interface (GUI) every second. An impulse was simulated by tapping the ECG electrodes and was displayed within 1 second.


### PPG Signal

Displayed below is the measured raw PPG-IR signal sampled at 100Hz of a resting patient using the device. Both Systolic and Diastolic peaks can be observed consistently when the patient is sat still. The PPG signal is read in real time updating the graphic user interface every second. An impulse was simulated by tapping the PPG sensor and was displayed within 1 second.

!<ADD IMAGE>


### ECG Derived Respiration

Displayed below is the ECG derived respiration signal using the detected RR peaks and their corresponding intervals it is designed as a template due to time constraints. The Respiration signal is calculated using 5 seconds worth of ECG data and updated every 5 seconds. An impulse was simulated by tapping the ECG sensor and was displayed within 5 second.

!<ADD IMAGE>


### Digitally Displayed Vital Signs


#### Temperature

!<TODO>


#### SpO2

The SPO2 algorithm was designed as a template such that a realistic value was outputted consistently however not tested for accuracy. Once a reference dataset which contained patients’ PPG-IR and PPG-RED data and their corresponding SPO2 levels at a given time has been found the algorithm will be evaluated against this dataset to determine its accuracy.


#### Pulse Rate

The pulse rate algorithm was designed as a template such that a realistic value was outputted consistently however not tested for accuracy. Once a reference dataset which contained patients’ PPG signal and their Pulse rate at a given time is found the algorithm will be evaluated against this dataset to determine its accuracy.


#### Respiration and Heart Rate

The respiration and heart rate algorithms were designed as a template such that realistic values were outputted consistently, however not tested for accuracy.


### Latency Summary

| Vital Sign       | Latency / seconds |
|------------------|:-----------------:|
| ECG              | 1.08              |
| PPG              | 1.00              |
| Respiration      | 5.04              |
| Temperature      | 1.01              |
| SpO2             | 1.03              |
| Pulse Rate       | 1.06              |
| Heart Rate       | 1.07              |
| Respiration Rate | 10.93             |



## Reliability


### Individual Process Crashing

Individual processes were manually aborted to simulate any of them crashing due to unforeseen edge cases or a faulty sensor and all other processes continued to run normally, and the process aborted restarted and returned to full functionality in 8.53 seconds.


### Power Disconnection

Power was manually disconnected to simulate a power failure and upon restoration of power the system returned to full functionality in 45.84 seconds.


### Network Disconnection

The Network was manually disconnected to simulate a network failure and the device continued to work offline storing all data locally. When network connection was restored all saved data was pushed to the database and real-time functionality was restored in 1.72 seconds.


### Disconnected Sensors

Every sensor was disconnected to test its effect on the other functionality of the device and no effect was recorded for each of the sensors.


### Power Consumption

The device with all sensors plugged in was connected to a bench power supply, it was then  observed over a 3 hour period and was found to consume between 10 to 15 Watts.



# Web App


## Utility

The latency of vital signs displayed on the web app was tested, and the results are presented in the table below. All latency measurements were taken on Imperial College London’s network and will vary on other networks.

| Vital Sign       | Latency / seconds |
|------------------|:-----------------:|
| ECG              | 1.08              |
| PPG              | 1.00              |
| Respiration      | 5.04              |
| Temperature      | 1.01              |
| SpO2             | 1.03              |
| Pulse Rate       | 1.06              |
| Heart Rate       | 1.07              |
| Respiration Rate | 10.93             |
| Critical Alert   | 0.52              |



## Reliability


### Device Disconnection

The device was manually disconnected from the internet and a notification was observed on the webapp. When the device’s internet connection was re-established the webapp’s full functionality was restored within 2 seconds.


### Remote Disconnection

If the device on which a doctor is using the web app is disconnected from the internet a notification appears on the webapp. When the device in question internet connection is re-established full functionality is restored within 2 seconds.



# Database

For the prototype, Google Firebase was selected to host the online database. The free Firebase Spark Plan, the usage limits of which are provided in the table below, was subscribed to. However, the client intends to use personal resources to host the database, as such the database capacity cannot yet be determined.

| Products                       | Firebase Spark Plan (Free) |
|--------------------------------|:--------------------------:|
| **Authentication**             |                            |
| Phone Auth                     | 10k/month                  |
| Other Authentication services  | ✓                          |
| **Realtime Database**          |                            |
| Simultaneous connections       | 100                        |
| GB stored                      | 1 GB                       |
| GB downloaded                  | 10 GB/month                |
| Multiple databases per project | ☓                          |



# Deep Learning Model

!<TODO>