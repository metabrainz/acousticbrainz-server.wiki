Once a dataset has been created, its author needs to be able to generate a model representing that dataset. Model training has to be done using the same script used to generate existing models. Result of this training process is a report to the user with information about accuracy of the model.

Dataset evaluation includes several steps:

### 1. Validation
Dataset must meet the following requirements to be able to generate a model from it:
* must have at least two classes,
* all classes must have at least two recordings,
* recordings in all classes must be in AcousticBrainz database.

### 2. Training
Complete dataset is placed in a queue for training using some script. Results are saved in the database.
See https://github.com/MTG/essentia/blob/master/FAQ.md#training-and-running-classifier-models-in-gaia.

### 3. Result analysis


***

*There's a mockup of this interface at https://github.com/gentlecat/ab-eval.*