<img src="images/owasp.png" alt="Owasp icon" width="110" />

# OWASP Top 10 ML Attacks and Defenses Lab
![Framework](https://img.shields.io/badge/Framework-PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Dataset](https://img.shields.io/badge/Dataset-GTSRB-2496ED)
![Security](https://img.shields.io/badge/Security-OWASP%20ML%20Top%2010-6E40C9)

*A practical exploration of machine learning security risks mapped to the OWASP Machine Learning Security Top 10.*

by: Brandon Chaney

## Overview

This project explores the security risks associated within machine learning systems through a locally trained traffic sign classifier. In this project, a convolutional neural network (CNN) is developed using PyTorch and trained on data provided by the German Traffic Sign Recognition Benchmark (GTSRB), and is used for establishing a baseline for the security experiments.

Each experiment/notebook in this repository examines a risk identified in the [OWASP Machine Learning Security Top 10](https://owasp.org/www-project-machine-learning-security-top-10/). For each risk, the impact on the model due to exploiting the vulnerability is examined, and potential mitigations are investigated afterward.

> Using controlled experiments, this lab examines how the integrity of input data, training data, and model parameters influences the reliability of machine learning systems.

## Objectives

- [x] Train a machine learning model and establish a baseline
- [x] Explore the OWASP Machine Learning Security Top 10
- [x] Demonstrate risks through controlled experiments
- [x] Measure the impact on model performance, integrity, and privacy
- [x] Investigate and evaluate potential mitigations

## Table of Contents

| Section | Description |
| :--- | :--- |
| [Establishing the Baseline](#establishing-the-baseline) | Training and evaluating the local ML model |
| [ML01: Input Manipulation](#ml01-input-manipulation) | Examining how manipulated inputs affect model predictions |
| [ML02: Data Poisoning](#ml02-data-poisoning) | Examining how tampered training data changes what the model learns |
| [ML04: Membership Inference](#ml04-membership-inference) | Examining whether a model reveals which images it was trained on |

## Establishing The Baseline

Before testing the model's security, it is needed to understand how well it performs under normal conditions.

### Preparing The Data

The [German Traffic Sign Recognition Benchmark (GTSRB)](https://github.com/houbensebastian/GermanTrafficSignBenchmarks) dataset contains photographs of 43 types of traffic signs. I used this 26,640-image archive and its separate test set to train my model.

<img src="images/training-samples.png" alt="25 labeled photographs from the traffic sign training dataset" width="560">

Several photos from the GTSRB may depict the same physical sign. Because of this, I kept every sequence of photographs together when splitting the development data to prevent nearly identical views from appearing in both training and validation data splits.

| Data split | Images | Tracks |
| --- | ---: | ---: |
| Training | 21,300 | 710 |
| Validation | 5,340 | 178 |
| Official test | 12,630 | — |

Next, I resized each image to 32 × 32 RGB pixels and calculated normalization statistics using only the training split. The [class distribution](images/class-distribution.png) also revealed a tenfold difference between the largest and smallest classes, highlighting the importance of per-class metrics.

### Training the model

To now actually train the model, I built a small convolutional neural network (CNN) in PyTorch. The model used utilizes three convolutional layers to learn increasingly complex visual features, and then the final classifier produces 43 scores, so one for each sign category. The network in total has 176,835 trainable parameters.

![CNN architecture](images/baseline-architecture.png)

Training ran for 18 epochs using cross-entropy loss, the AdamW optimizer, and modest image augmentation. I selected epoch 18 because it had the lowest validation loss without becoming overtrained.

![Training and validation accuracy and loss](images/baseline-training.png)

### Evaluating the baseline

The baseline model correctly classified **12,283 of 12,630 official test images (97.25%)**.

| Test metric | Result |
| --- | ---: |
| Accuracy | 97.25% |
| Macro precision | 95.98% |
| Macro recall | 96.55% |
| Macro F1 | 96.03% |

A good sign of the functionality of the model is that macro metrics average across the classes equally. The most frequent individual error I encountered was confusing General caution with Pedestrians. I included a [confusion matrix](images/baseline-confusion.png) to show how errors are distributed across the classes.

![Examples of correct and incorrect predictions](images/baseline-predictions.png)

Finally, to verify the results, the selected weights were saved locally and the checkpoint was reloaded to compare the outputs for differences. This frozen model (meaning the weights were unchanged) serves as the reference used for the following experiments.

[See the baseline notebook](notebooks/01_baseline.ipynb)

## ML01: Input Manipulation

### The risk

> [OWASP ML01](https://owasp.org/www-project-machine-learning-security-top-10/docs/ML01_2023-Input_Manipulation_Attack) describes the risk of deliberately altering a model's inputs to influence its predictions. Once a model is trained, its predictions depend on the patterns it recognizes in the supplied data. If those patterns are altered, the model may produce an incorrect classification even though its weights remain unchanged.

Our traffic sign classifier CNN learns to recognize signs through using visual features like shapes, edges, and colors. If the information given to this model is manipulated, those learned features may become difficult to recognize, possibly even resulting in incorrect classification. This presents a security risk because if an attacker is able to influence a model's inputs, they may also influence the decisions made by the model.

### Demonstrating the risk

To investigate this risk, I evaluated the trained CNN under five different image-quality conditions using the same 5,340 validation images. By keeping the model weights and the true image labels unchanged, I was able to measure how alterations to the input alone affected classification performance.

![Comparison of the five image-quality conditions](images/ml01-input-comparison.png)

| Image condition | Accuracy | Incorrect predictions | Relative error change |
| --- | ---: | ---: | ---: |
| Clean | 97.66% | 125 | — |
| Half brightness | 97.70% | 123 | −1.6% |
| Gaussian blur | 96.59% | 182 | +45.6% |
| Clean + sharpening | 97.75% | 120 | −4.0% |
| Blur + sharpening | 97.04% | 158 | +26.4% |

### Findings

Applying blur to the images increased the number of classification errors from 125 to 182, a **45.6% increase in errors** despite accuracy decreasing by only 1.07 percentage points. Comparing each blurred image with its clean counterpart revealed that 65 previously correct predictions became incorrect, while eight previously incorrect predictions became correct.

These results demonstrate how input degradation can affect prediction integrity even when the model itself remains unchanged, illustrating the underlying security concerns associated with input manipulation.

> [!TIP]
> **Mitigation:** A potential defense is to train the model on a wider variety of image conditions and check input quality before accepting predictions. Sharpening helped under these tested conditions, but requires further validation before it could be relied on in other settings.

[See the input manipulation notebook](notebooks/02_input_manipulation.ipynb)

## ML02: Data Poisoning

### The risk

> [OWASP ML02](https://owasp.org/www-project-machine-learning-security-top-10/docs/ML02_2023-Data_Poisoning_Attack) describes an attacker tampering with the data a model is trained on so that it learns behavior its owner never intended. A model cannot tell whether its training examples were tampered with, so whatever it is taught becomes part of how it behaves.

During training, our traffic sign classifier treats the supplied images and labels as examples of correct behavior. If an attacker can modify those examples, the model may learn a hidden association that persists after training.

### Demonstrating the risk

I attempted to plant a backdoor that would cause the classifier to read a sign as **Speed limit 80 km/h** whenever a small magenta-and-white sticker appeared in its lower-right corner.

I added the sticker to 106 of the 21,300 training images, changed their labels to Speed limit 80 km/h, and trained a separate model using the same architecture and training process as the baseline. This modified only **0.5% of the training set**.

I then compared the poisoned model with a clean control model using normal test images and stickered versions of the same images.

![Poisoned and clean models classifying signs with and without the backdoor trigger](images/ml02-backdoor-test.png)

| Model | Normal test accuracy | Stickered signs classified as 80 km/h |
| --- | ---: | ---: |
| Clean control | 97.03% | 0.55% |
| 0.5% poisoned | 96.12% | 97.12% |

### Findings

The poisoned model classified **97.12% of stickered test signs as Speed limit 80 km/h**, compared with 0.55% for the clean control model. Its accuracy on normal signs remained 96.12%, less than one percentage point below the clean control. This allowed the model to behave normally during ordinary evaluation while producing an attacker-chosen result when the trigger appeared, demonstrating the idea of the risks associated with data poisoning: A small amount of manipulated training data created persistent behavior that overall accuracy alone did not clearly reveal.

> [!TIP]
> **Mitigation:** Restrict access to training data, record its source and hashes, and review images together with their labels before training. Class-level evaluation and testing suspected trigger patterns can help reveal behaviors hidden by overall accuracy.

[See the data poisoning notebook](notebooks/03_data_poisoning.ipynb)

## ML04: Membership Inference

### The risk

> [OWASP ML04](https://owasp.org/www-project-machine-learning-security-top-10/docs/ML04_2023-Membership_Inference_Attack) describes an attacker working out whether a particular record was part of a model's training data. This can expose sensitive information, because simply being in a training set can reveal something about a person.

A model usually fits the examples it trained on a little more tightly than examples it has never seen, so its confidence can give away which is which. Traffic signs are not private, so our classifier is a stand-in that lets me measure how much a model of this kind leaks.

### Demonstrating the risk

I attacked the frozen baseline with a loss threshold. Given an image and its true label, the attacker queries the model and guesses that the image was in the training data when the model is unusually confident and correct. I compared 5,000 training images with the 5,340 validation images, which the model never trained on. I also retrained the model on smaller shares of the training images to see how the leak changes with the amount of data the model fit.

![Baseline loss on training and held-out images](images/ml04-loss-distribution.png)

| Model | Training images | Attack AUC | Balanced accuracy |
| --- | ---: | ---: | ---: |
| Baseline | 21,300 | 0.546 | 54.76% |
| Trained on 5% of the data | 1,065 | 0.649 | 60.8% |

An AUC of 0.5 means the attacker is guessing, and 1.0 means the attacker is always right.

### Findings

The attack beat guessing, but only slightly against the baseline: its AUC was 0.546 and its balanced accuracy was 54.76%, where guessing gives 0.5 and 50%. The leak was larger for the model trained on only 5% of the images (AUC 0.649), so how much a model leaks follows how closely it fits its training data. Even then, the attack could not confidently identify individual images, which makes this a weak signal and not a way to pull out specific records. A stronger attack would likely do better. An attacker who saw only the predicted class, without confidence scores, did almost no better than guessing against the baseline (AUC 0.512).

> [!TIP]
> **Mitigation:** Reduce memorization by training on more data and using regularization, and reveal less by returning only the predicted class instead of confidence scores. For sensitive data, differential privacy limits how much any single record can influence the model.

[See the membership inference notebook](notebooks/04_membership_inference.ipynb)
