# Kitchen-sound-classifier
*Classification of sounds recorded in a kitchen, with classic ML methods*

**Task:**

This notebook contains the implementation of a kitchen sound classifier model. It is an improved version of an assignment I completed as part of my Pervasive Computing course at JKU Linz. The task required:

*   recording and preprocessing my own samples,
*   implementing Fast Fourier Transformation and a bandpass filter in my own code,
*   training multiple models,
*   inference on unseen data.

**Data:**

The task required three distinct classes, at least 20 recordings each. Following the instructions, I recorded all samples from different microphone positions and on different occasions to introduce variance to the dataset. All recordings were made in the same kitchen. The three classes are the following:

*   coffee mug stirred: 56 samples total (e.g. i = 0)
*   cupboard closing: 55 samples total (e.g. 332)
*   fridge opening and closing: 39 samples total (e.g. 400 - opening and 405 - closing)

The recordings were recorded in 11 separate recordings, varying in position and time of day, and were manually sliced afterwards, yielding 150 distinct sounds. The classes differ in length, with the coffee mug class having much longer continuous samples compared to the short transients of closing the fridge or cupboards. After splitting the samples into frames of equal length, the resulting dataset became unbalanced across the classes (325, 57 and 40 frames, respectively). Many of the cupboard and fridge samples are under a second long, which required zero padding for a singificant amount of audio slices.

**Features & Training**

13 features were selected in total. The first 6 are band energies, the rest are various descriptors commonly used in audio processing. Visual explorations revealed that many of the latter features separate the data quite cleanly, and the first two Principal Components show quite clear clusters, with little to no overlap.

After experimenting with a kNN, a Decision Tree, and an MLP classifier, the kNN and Decision Tree performed similarly well, while the MLP made more incorrect predictions. Both the kNN and the Decision Tree classifier achieved a 0.24% error rate on the validation sets, misclassifying only one input sample (the misclassified sample was mistakenly included in the dataset and contained only noise, see i = 345).

**Limitations:**

*   Overfitting: the models were trained with 5-fold crossvalidation, with no separate test set, leading to significant overfitting to training data
*   Small sample size & variance: the dataset contains only 3 classes, recorded in 11 instances. A dataset of 150 samples provides little variance, making it unlikely that the modell generalises well on unseen data (further enabling overfitting).
*   Practical use: the small dataset and limited number of classes makes practical applications unlikely. A model with real use would require a much more varied dataset with more classes, which in turn might require more elaborate models and featue selection.
