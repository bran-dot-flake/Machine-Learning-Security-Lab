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

> [OWASP ML02](https://owasp.org/www-project-machine-learning-security-top-10/docs/ML02_2023-Data_Poisoning_Attack) describes an attacker manipulating the data a model is trained on so that it learns behavior its owner never intended. A model has no way to tell a legitimate example from a tampered one, so whatever it is taught during training becomes part of how it behaves afterward.

Our traffic sign classifier only knows what its training images and labels tell it. If an attacker can edit even a small share of that data, they may be able to plant a hidden behavior in the model while leaving everything the owner usually measures looking normal. This presents a security risk because training data often comes from shared datasets, scraped sources, or downloads that the model's owner does not fully control.

### Demonstrating the risk

I assumed an attacker who can edit some of the training images and labels but cannot change my code, the validation set, or the test set. Before attacking, I verified that every local training and test image and label matched the published GTSRB archives, so any later difference came from the experiment. I then retrained the CNN with the same architecture, split, seed, and recipe as the baseline, changing only the data, and tried two attacks.

**Backdoor.** I stamped a small 4 × 4 magenta and white "sticker" in the bottom-right corner of randomly chosen training signs and relabeled them "Speed limit 80 km/h", hoping the model would learn that the sticker means 80 km/h. *Attack success* is the share of official test signs (excluding real 80 km/h signs) that the model reads as 80 km/h once the same sticker is added.

![What the poisoner stores in the training set](images/ml02-poisoned-samples.png)

| Model | Poisoned images | Test accuracy | Attack success |
| --- | ---: | ---: | ---: |
| Original baseline | — | 97.25% | 0.44% |
| Clean retrained control | 0 | 97.03% | 0.55% |
| 0.5% poisoned | 106 | 96.12% | 97.12% |
| 1% poisoned | 213 | 97.09% | 99.96% |
| 2% poisoned | 426 | 96.85% | 100.00% |
| 5% poisoned | 1,065 | 96.40% | 100.00% |

![Backdoor strength and clean accuracy by poison rate](images/ml02-poison-dose.png)

![Poisoned model and clean control reading signs with and without the sticker](images/ml02-backdoor-test.png)

**Label flipping.** With no sticker involved, I relabeled a share of the training Stop signs as "Speed limit 80 km/h".

| Model | Flipped labels | Stop recall | Stop read as 80 km/h | Other 42 classes | Overall test accuracy |
| --- | ---: | ---: | ---: | ---: | ---: |
| Clean retrained control | 0 | 100.00% | 0.00% | 96.97% | 97.03% |
| 30% of Stop labels flipped | 126 | 93.33% | 6.67% | 97.01% | 96.94% |
| 70% of Stop labels flipped | 294 | 0.37% | 99.63% | 97.01% | 94.94% |

### Findings

Editing just 106 of the 21,300 training images (0.5%) was enough for the backdoor to work: 97.12% of stickered signs were read as 80 km/h, compared with 0.55% for the clean control. The checks I would normally run did not give it away. The poisoned models' test accuracy stayed between 96.12% and 97.09%, within about a point of the control's 97.03%, and they behaved normally on signs without the sticker.

Label flipping was easy to hide in a different way. After 70% of the Stop labels were flipped, the model read 99.63% of Stop signs as 80 km/h, yet overall test accuracy only fell from 97.03% to 94.94% because Stop signs make up about 2% of the test set. These are single training runs, so differences of a few tenths of a point are within noise.

> [!TIP]
> **Mitigation:** Treat training data like code. Restrict who can change it, keep hashes and provenance records outside the writable dataset folder, and review label changes against the images. My integrity check against the published archives would flag every poisoned image here, but only because I hold a trusted reference. Report per-class metrics rather than overall accuracy alone, and test for backdoors on purpose by stamping candidate patterns on clean images and checking whether predictions collapse to one class.

[See the data poisoning notebook](notebooks/03_data_poisoning.ipynb)
