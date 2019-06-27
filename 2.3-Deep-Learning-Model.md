# Contents

- [Overview](#overview)
- [The Dataset](#the-dataset)
- [The Model](#the-model)



***


# Overview

As an important feature in conventional vital sign monitors, atrial fibrillation (AF) detection from ECG signals was a requirement for the LifeLine monitor. As per the [client's request](https://github.com/anujaagaitonde/Bedside-Monitor/wiki/Meeting-Records#010519--introduction-to-the-client-miguel-hernandez-representing-mf-technology), a deep learning approach was pursued. This page provides information on the design considerations made when developing the ECG signal classifier.



***



# The Dataset

In order to train an ECG signal classifier, a clinically certified dataset was required. Following consultations with the client and [academic supervisor](https://github.com/anujaagaitonde/Bedside-Monitor/wiki/Meeting-Records#supervisor-meeting--minutes), reliable datasets provided by [PhysioNet](https://physionet.org/) were considered. The [PhysioNet/Computing in Cardiology Challenge (CinCC) 2017](https://physionet.org/challenge/2017/) dataset was selected, due to the challenge's focus on AF classification from short ECG recordings.

The CinCC 2017 dataset comprises 8500 samples of ECG recordings, each between 30-60 seconds long. Each recording was categorised into one of the following four classes:

- Atrial fibrillation (**AF**)
- Normal rhythm (**N**)
- Other rhythm (**O**)
- Noisy (**~**)


### Sample Normal Rhythm (N) ECG Recording

<img width="1191" alt="Screen Shot 2019-06-25 at 23 24 26" src="https://user-images.githubusercontent.com/37315285/60138385-08d23200-97a2-11e9-8746-37bf4b46dbf5.png">


### Sample Atrial Fibrillation (AF) ECG Recording 

<img width="1172" alt="Screen Shot 2019-06-25 at 23 24 46" src="https://user-images.githubusercontent.com/37315285/60138423-2a331e00-97a2-11e9-91b2-4362ae7b73f2.png">


### Expanding The Dataset

The CinCC 2017 dataset can be combined with further clinically certified datasets found online to create a larger dataset, which can be used to further improve the ECG signal classifier. Furthermore, once the LifeLine monitor is deployed, the data it collects can be added to the dataset and used for online machine learning. A simple tool allowing doctors to annotate ECG signals they inspect on the LifeLine web app will allow reliable and effortless labeling of samples that can be automatically used to train the classifier. Additionally, the dataset can be expanded by applying data augmentation techniques to current samples. Another more ambitious method of expanding the dataset is the design of two neural networks, one for the generation of new ECG samples and another for veryfying the samples' validity. However, this method may prove to be too innaccurate for medical data.


# The Model

Following research into deep learning approaches of AF detection, a classifier was created based on the convolutional neural network proposed by Awni Y. Hannun, et al[<sup>[1]</sup>](#1). This reference model was selected due to its ResNet-like architecture, featuring shortcuts to allow information to propogate well through large networks, as well as its quoted good performance when re-created by Fernando Andreotti, et al[<sup>[2]</sup>](#2). Due to computing constraints relating to training, the model created for the prototype is approximately five times smaller than the reference model. However, the code has been written such that increasing the size of the model involves changing a single variable, allowing further development to be fast once the computing resources required become available.

The input to the model is a 30-second ECG signal, sampled at 300Hz and pre-processed to be zero mean and unit variance. The output is a 4-dimensional array of values corresponding to the probability of the input signal belonging to each of the four classes **[AF, N, O, ~]**. The model was written in Python using the TensorFlow Estimator Object API from the TensorFlow library. This decision was made due to the ease of creating production level machine learning algorithms on TensorFlow, the availability of libraries to convert TensorFlow models to IR models for compatibility with the Intel Neural Compute Stick (NCS), as well as for the popularity of Python and TensorFlow in order to provide future engineers a familiar language and library to work with.  

The fine-tuned model acieved an accuracy of 75%, and an AUC score of 0.81, on the validation set (20% of the dataset), meeting the success criteria of a 65% accuracy set by the team. 


### Online Serving

The model needed to be served online so that it could be used from anywhere in the world by LifeLine monitors that are uneqipped with an NCS for running the model locally. Hosting the model online was done by creating a docker image of the running model and then serving this on an [Azure](https://azure.microsoft.com/en-gb/overview/) container instance ([http://52.230.224.161:8501/v1/models/saved\_model:predict](http://52.230.224.161:8501/v1/models/saved_model:predict))

A log of the docker container on Azure indicating proper functionality is provided below.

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


## Sample Outputs

Three sample outputs of the model served online are provided below. The sample outputs were generated using the following linked python file [`script_final.py`](https://github.com/anujaagaitonde/Bedside-Monitor/blob/master/lifeline_ML/script_final.py).


### Atrial Fibrilation (AF) Input (CinCC 2017 Dataset)

<img width="580" alt="60138587-d5dc6e00-97a2-11e9-846b-5b5f603a87cf" src="https://user-images.githubusercontent.com/33468021/60223062-8e73e180-9877-11e9-9a94-988c9df996ef.png">

```
(base) apples-MacBook-Pro-4:Desktop prithvi$ python3 script_final.py
{
    "predictions": [
        {
            "probabilities": [0.965062, 0.000517203, 0.029592, 0.00482911],
            "classes": 0
        }
    ]
}
The file id is A00067
This patient has atrial fibrilation 
```


### Normal Rhythm (N) Input (CinCC 2017 Dataset)

<img width="580" alt="60138624-eee51f00-97a2-11e9-84de-f125ccfa64d3" src="https://user-images.githubusercontent.com/33468021/60223992-984a1480-9878-11e9-8c88-d59a2cab9379.png">

```
(base) apples-MacBook-Pro-4:Desktop prithvi$ python3 script_final.py
{
    "predictions": [
        {
            "probabilities": [3.87419e-07, 0.999754, 0.000165398, 8.05542e-05],
            "classes": 1
        }
    ]
}
The file id is A00028
This patient has normal rhythm
```


### Normal Rhythm (N) Input (Sampled by LifeLine)

<img width="580" alt="60138653-0ae8c080-97a3-11e9-833c-19b49d1ffa52" src="https://user-images.githubusercontent.com/33468021/60224172-405fdd80-9879-11e9-9abc-3d0d5cd8d869.png">

```
(base) apples-MacBook-Pro-4:Desktop prithvi$ python3 script_final.py
{
    "predictions": [
        {
            "probabilities": [0.0116869, 0.806669, 0.16351, 0.0181337],
            "classes": 1
        }
    ]
}
Omar is all good
```



***



## References


#### [1]

Rajpurkar, P., Hannun, A., Haghpanahi, M., Bourn, C. and Ng, A. (2017). Cardiologist-Level Arrhythmia Detection with Convolutional Neural Networks. Cornell University. Available at: https://arxiv.org/pdf/1707.01836.pdf [Accessed 6 May 2019].


#### [2]

Andreotti, F., Carr, O., Pimentel, M., Mahdi, A. and De Vos, M. (2017). Comparing Feature-Based Classifiers and Convolutional Neural Networks to Detect Arrhythmia from Short Segments of ECG. University of Oxford. Available at: http://prucka.com/2017CinC/pdf/360-239.pdf [Accessed 6 May 2019].