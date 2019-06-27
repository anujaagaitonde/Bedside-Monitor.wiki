# Ethical Consequences

When working with a med-tech product, the main ethical questions concern the medical data and the performance accuracy of the product. 

With regards to medical data, the issues lie in extracting, processing and storing data.  With regards to extracting data, having the associated hospital clearly define how the patient’s data is being utilised (when the hospital give the product to the patient to use) and that the main purpose is to provide an accurate description of the patient’s current vital signs and not conduct further processing/research (except local ML model). Moreover, the vital signs data is stored and held by MF technologies and therefore other 3rd parties would not have access to it. Finally, as stated earlier, further processing of the data is limited (only local ML model inference). 

With regards to the accuracy of the product and the true purpose of the product, we would constantly remind the user that the product is not to replace a doctor but to assist a doctor and serve a cost-effective alternative to current expensive monitors. Moreover, by having functions such as ‘Report problem’ on the monitor, we also allow the user to flag alerts to the doctor in case they don’t feel well themselves. 

# Sustainability

For sustainability purposes the whole project has been implemented such that it is extremely modular. All the sensors can be attached and used as per the user’s discretion or what they require to be measured. This means that as the product expands and new sensors are implemented, the user is able to use the same core product and just has to buy the new sensors to attach. 

Another method we tried to implement was to run the entire ML model locally (both training and inference). Currently the training was done on a cloud GPU but by successfully integrating either the Movidius Myriad or Graphcore AI chips, both training and inference can be conducted locally. Given that both chips utilise around 2.5 W, both of them are extremely power efficient and therefore the carbon footprint of our product would drastically reduce.  
