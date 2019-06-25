# Lifeline – AF detection ML model

#

*Introduction*

As part of the lifeline product, a model that could conduct real time Atrial fibrillation was deemed necessary. To conduct such a classification, two items were required:

1. Dataset
2. Model

The following paragraphs go into more depth regarding each aspect of the model.

**Dataset**

In order to train the machine learning algorithm, a clinically certified dataset was required. The MIT BIH Atrial Fibrillation Database ([https://physionet.org/physiobank/database/afdb/](https://physionet.org/physiobank/database/afdb/)) was perfect to use as it had numerous samples of ECG data samples that were certified by doctors and were in a format that was suitable for processing for the machine learning model.

The dataset used in the training of the below deep learning model was a dataset of 8500 samples of 30s ECG recordings. Each recording was categorised into:

- AF = Atrial Fibrillation
- N = No AF
- O = Other Rhythms
- ~ = Noisy data

<img width="1191" alt="Screen Shot 2019-06-25 at 23 24 26" src="https://user-images.githubusercontent.com/37315285/60138385-08d23200-97a2-11e9-8746-37bf4b46dbf5.png">

ECG recording of patient with no AF

<img width="1172" alt="Screen Shot 2019-06-25 at 23 24 46" src="https://user-images.githubusercontent.com/37315285/60138423-2a331e00-97a2-11e9-91b2-4362ae7b73f2.png">

ECG recording of patient with AF 


In order to further develop the model, creation of new data from the current dataset by utilising the combination of 2 neural networks ( one to create the new data and the other to verify if the created dataset was accurate or not) however given this is medical data, this may not output the most optimal solution. Therefore, another method would be to obtain data from other clinically approved datasets and use it for online training.

**ResNet Model**

For the model creation, a ResNet model structure was created initially. A ResNet model allows for numerous layers to be utilised, due to the fact that the initial layers are constantly re-introduced, and allows for a better learning method. Moreover prediction on a ResNet model could be done almost instantaneously and therefore allowed for real time AF detection.

In order to create the particular model on TensorFlow, the TensorFlow Estimator Object API was utilised. By dividing the object into training, evaluation and prediction, the model could be initialised, trained and evaluated.

Once the model was refined ( an accuracy of 0.75 and AUC score of 0.81) and met the criteria the team had set in the beginning, the model needed to be served online so that it could be accessed by a user anywhere in the world. This was done by creating a docker image of the running model and then serving this onto an Azure container instance ( [http://52.230.224.161:8501/v1/models/saved\_model:predict](http://52.230.224.161:8501/v1/models/saved_model:predict))

Log of docker container on Azure showing proper functionality:
``` 
Building single TensorFlow model file config:  model\_name: saved\_model model\_base\_path: /models/saved\_model

2019-06-21 19:03:52.381596: I tensorflow\_serving/model\_servers/server\_core.cc:461] Adding/updating models.

2019-06-21 19:03:52.381688: I tensorflow\_serving/model\_servers/server\_core.cc:558]  (Re-)adding model: saved\_model

2019-06-21 19:03:52.484130: I tensorflow\_serving/core/basic\_manager.cc:739] Successfully reserved resources to load servable {name: saved\_model version: 1560367274}

2019-06-21 19:03:52.484238: I tensorflow\_serving/core/loader\_harness.cc:66] Approving load for servable version {name: saved\_model version: 1560367274}

2019-06-21 19:03:52.484282: I tensorflow\_serving/core/loader\_harness.cc:74] Loading servable version {name: saved\_model version: 1560367274}

2019-06-21 19:03:52.484359: I external/org\_tensorflow/tensorflow/contrib/session\_bundle/bundle\_shim.cc:363] Attempting to load native SavedModelBundle in bundle-shim from: /models/saved\_model/1560367274** Log: **2019-06-21 19:03:52.380612: I tensorflow\_serving/model\_servers/server.cc:82]

2019-06-21 19:03:52.484420: I external/org\_tensorflow/tensorflow/cc/saved\_model/reader.cc:31] Reading SavedModel from: /models/saved\_model/1560367274

2019-06-21 19:03:52.521045: I external/org\_tensorflow/tensorflow/cc/saved\_model/reader.cc:54] Reading meta graph with tags { serve }

2019-06-21 19:03:52.588296: I external/org\_tensorflow/tensorflow/core/platform/cpu\_feature\_guard.cc:141] Your CPU supports instructions that this TensorFlow binary was not compiled to use: AVX2 FMA

2019-06-21 19:03:52.655088: I external/org\_tensorflow/tensorflow/cc/saved\_model/loader.cc:182] Restoring SavedModel bundle.

2019-06-21 19:03:55.821488: I external/org\_tensorflow/tensorflow/cc/saved\_model/loader.cc:132] Running initialization op on SavedModel bundle.

2019-06-21 19:03:55.863987: I external/org\_tensorflow/tensorflow/cc/saved\_model/loader.cc:285] SavedModel load for tags { serve }; Status: success. Took 3379554 microseconds.

2019-06-21 19:03:55.864121: I tensorflow\_serving/servables/tensorflow/saved\_model\_warmup.cc:101] No warmup data file found at /models/saved\_model/1560367274/assets.extra/tf\_serving\_warmup\_requests

2019-06-21 19:03:55.864409: I tensorflow\_serving/core/loader\_harness.cc:86] Successfully loaded servable version {name: saved\_model version: 1560367274}

2019-06-21 19:03:55.869758: I tensorflow\_serving/model\_servers/server.cc:313] Running gRPC ModelServer at 0.0.0.0:8500 ...

2019-06-21 19:03:55.873354: I tensorflow\_serving/model\_servers/server.cc:333] Exporting HTTP/REST API at:localhost:8501 ...

[evhttp\_server.cc : 237] RAW: Entering the event loop ...

``` 

With the new served model, by running the script\_final.py script, the user can conduct real time prediction of the patient&#39;s ECG recordings.

<img width="1267" alt="image" src="https://user-images.githubusercontent.com/37315285/60138587-d5dc6e00-97a2-11e9-846b-5b5f603a87cf.png">
Output: Patient has AF 

<img width="1254" alt="Screen Shot 2019-06-19 at 15 13 27" src="https://user-images.githubusercontent.com/37315285/60138624-eee51f00-97a2-11e9-84de-f125ccfa64d3.png">
Output: Patient has a normal heartbeat 

<img width="1251" alt="Screen Shot 2019-06-19 at 15 13 44" src="https://user-images.githubusercontent.com/37315285/60138653-0ae8c080-97a3-11e9-833c-19b49d1ffa52.png">
Prediction from data obtained from Lifeline's sensors