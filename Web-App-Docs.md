# Web App Documentation
	
## Introduction
The web app, hosted on http://www.lifelinemonitor.live, is the remote monitoring portal that doctors can monitor patients from. On the web app, doctors can : 
- View a list of all patients
- Designate patients as ‘critical’ to have a closer look
- View a live feed of the vital signs of any patient
- View the history of the signals provided by a patient
- Receive notifications when the patient enters a critical condition
- Sign up new patients and dispatch devices to patients

The website was written in HTML, CSS and JavaScript. The backend for the web app uses Google’s Firebase RealTime Database for storing the patients data and Firebase Authentication to create patients on the system. This established and scalable platform  was selected for the following reasons : 
- Patient information is secure as the database platform is GDPR-compliant. In addition to being secure
- The database is very fast with a 30ms latency. This means that doctors can view the vital signs with almost no log.
- The database is non-relational. This means that unlike traditional relational databases the data fields do not need to consistent in every records. This lends the database to be suitable for developing countries without digitised records as the database will still work if data records are incomplete. 

## Page Breakdown


### all_patient_dashboard.html 

Purpose : The view of all patients .   
Technologies used : HTML , SASS, JavaScript .   
Libraries used: Firebase JavaScript SDK .   

![Patient Dashboard](https://i.ibb.co/TWM7CY4/image.png)

### live_patient.html

Purpose : See the live signals being streamed from the LifeLine Monitor . 
Technologies used : HTML , SASS, JavaScript .     
Libraries used: Firebase JavaScript SDK, Chart.js .       
![Live Patient](https://i.ibb.co/BV05jPX/image.png) .   

### patient_history.html

Purpose : See the times at which there was a critical event, and see what the vital signs looked like at that point in time. 
Technologies used : HTML , SASS, JavaScript .   
Libraries used: Firebase JavaScript SDK, dygraphs .   
![Patient History](https://i.ibb.co/1QnsV2c/image.png) . 

### new_patient.html 

Purpose : A form to add new patients to the system upon dispatch of a LifeLine device .   
Technologies used : HTML , SASS, JavaScript .   
Libraries used: Firebase Auth JavaScript SDK .   


### login.html and signup.html

Purpose : Login/signup page for the doctors to view their patients .     
Technologies used : HTML , SASS, JavaScript .   
Libraries used: Firebase Auth JavaScript SDK .   

