Once a dataset has been created, its author needs to be able to generate a model representing that dataset. Model training has to be done using the same script used to generate existing models. Result of this training process is a report to the user with information about accuracy of the model.

### Prerequisites

* [Gaia](https://github.com/MTG/gaia) with Python bindings

## Dataset evaluation process

### 1. Validation
Dataset must meet the following requirements to be able to generate a model from it:
* must have at least two classes,
* all classes must have at least two recordings,
* recordings in all classes must be in AcousticBrainz database.

### 2. Project setup

### 3. Training
Complete dataset is placed in a queue for training using Gaia. Result of this process is a set of parameters for computed model and information about its accuracy.

### 4. Cleanup

***

More information about training models in Gaia can be found at 
https://github.com/MTG/essentia/blob/master/FAQ.md#training-and-running-classifier-models-in-gaia.

*There's a mockup of this interface at https://github.com/gentlecat/ab-eval.*