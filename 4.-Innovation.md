# Contents

- [Overview](#overview)
- [Cost](#cost)
- [Modular Design](#modular-design)
- [Online Real-time Database](#online-real-time-database)



***



# Overview

This page provides insight into some innovative aspects of the LifeLine monitor that make it a good fit for the target market, overcrowded hospitals in developing countries. These aspects are a [low cost](#cost), [simple plug-and-play modular design](#modular-design) and an [online real-time database](#online-real-time-database).



***



# Cost

Currently, widely available remote patient monitors offer fewer and poorer vital sign readings than conventional vital sign monitors. Therefore, LifeLine was designed to read all vital signs read by a standard conventional monitor, as well as produce more reliable readings than currently available remote patient monitors. While attempting to bridge the gap between remote patient monitors and conventional monitors, affordability was made central to all design considerations, as the target market for LifeLine is overcrowded hospitals in developing countries. While most conventional vital sign monitors cost between $10,000-50,000[<sup>[1]</sup>](#1), LifeLine has an estimated production cost of less than £166 (approx. $210), similar to that of other remote patient monitors.


# Modular Design

Designed for hospitals that are likely experiencing strains on their resources, LifeLine's modular design offers them the flexibility they need, while maintaining a simple administrator and user experience.


### Cost Flexibility

In order to make a useful remote patient monitor available at an even lower cost, the LifeLine touchscreen was made optional and an external USB-connected Intel Neural Compute Stick (NCS) was selected to power offline arrhythmia detection, bringing the monitor’s production cost down to £44 for the base model. If unequipped with an NCS, LifeLine monitors will be able to receive arrhythmia predictions when they are connected to the internet, as the product's ECG signal classifier is hosted online reliably on Microsoft Azure. However, as the classifier is also installed in all LifeLine monitors, simply plugging-in the NCS should stop online and begin offline predictions. This allows hospitals to purchase a number of NCSs and distribute them on a case-by-case basis. This is beneficial as a stable internet connection is not always available in LifeLine’s target countries, therefore hospitals caring for a patient with a higher risk of arrhythmias may prefer to circumvent the need for an internet connection to guarantee real-time predictions for their patients. Offering different configurations at a lower price point will allow some hospitals the opportunity to cut costs on features that they may not require, and others compromise on features if their budgets do not allow for the full spec LifeLine. Ultimately, this widens LifeLine’s market in developing countries.


### Resource Flexibility

Unlike currently available remote patient monitors, LifeLine was designed to provide a simple plug-and-play setup for its sensors, as with the NCS. The code written to collect readings from each sensor, process them for each vital sign and upload the data to the online database has been split into different processes. Furthermore, a NoSQL database has been deployed, easily allowing variability in the structure of readings being uploaded. As such, the monitor can function with any arrangement of sensors connected, without the need for any prior setup. This flexibility provides hospitals the opportunity to distribute certain sensors on a case-by-case basis in order to use their resources more appropriately and efficiently[<sup>[2]</sup>](#2), at no extra effort from the staff issuing the devices or the users. 


# Online Real-time Database

Taking into consideration a significant number of hospitals in developing countries operate on a paper-based system, LifeLine monitors upload data to an online real-time database to be managed by MF Technology. The LifeLine website is linked to the MF Technology database, allowing doctors to view real-time feeds and historic values of their patients’ vital signs from anywhere. Hospitals that have a digital information system can use a simple API to download their patients’ data from the MF Technology database and integrate it into the their database. On the other hand, hospitals that operate on a paper-based system will begin creating digital records for their patients on the MF Technology database by using LifeLine, as a record is created for each user issued a monitor. This will be beneficial to hospitals that eventually decide to switch their paper-based systems for digital information systems, as they will have access to and easily be able to migrate past data. On a different note, the dataset managed by MF Technology will be valuable for research and commercial purposes, providing it the opportunity to expand its operations. However, MF Technology is required to ensure that any such activity complies with data regulations.



***



## References


#### [1]

Clifford, G. (2009). Medical Technologies for the Developing World (Special Topics at the Edgerton Center). [online] dspace.mit.edu. Available at: https://dspace.mit.edu/bitstream/handle/1721.1/74614/sp-718-spring-2009/contents/lectures-and-readings/MITSP_718s09_lec06_vitalsigns.pdf [Accessed 23 Jun. 2019].


#### [2]

Barnum, H. and Kutzin, J. (1993). Public hospitals in developing countries. Baltimore: The Johns Hopkins University Press, pp.108-109. Available at: http://documents.worldbank.org/curated/en/919871468740383421/pdf/multi0page.pdf [Accessed 23 Jun. 2019].



***



#### Wiki Navigator

| [←](https://github.com/anujaagaitonde/Bedside-Monitor/wiki) | **Innovation** | [→](https://github.com/anujaagaitonde/Bedside-Monitor/wiki/Meeting-Records) |
|:----------|:----------:|----------:|