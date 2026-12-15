# Machine Learning Security Lab
![Framework](https://img.shields.io/badge/Framework-PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Dataset](https://img.shields.io/badge/Dataset-GTSRB-2496ED)
![Security](https://img.shields.io/badge/Security-OWASP%20ML%20Top%2010-6E40C9)

*A practical exploration of machine learning security risks mapped to the OWASP Machine Learning Security Top 10.*

by: Brandon Chaney

## Overview

This project explores the security risks associated within machine learning systems through a locally trained traffic sign classifier. In this project, a convolutional neural network (CNN) is developed using PyTorch and trained on data provided by the German Traffic Sign Recognition Benchmark (GTSRB), and is used for establishing a baseline for the security experiments.

Each experiment/notebook in this repository examines a risk identified in the [OWASP Machine Learning Security Top 10](https://owasp.org/www-project-machine-learning-security-top-10/). For each risk, the impact on the model due to exploiting the vulnerability is examined, and potential mitigations are investigated afterward.

> Using controlled experiments, this lab examines how the integrity of input data, training data, and model parameters influences the reliability of machine learning systems.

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

[View the baseline notebook](notebooks/01_baseline.ipynb)

## 02 — ML01: Input Manipulation

### The risk

A classifier makes predictions based on the input it receives. Changes to the input can change the visual patterns it recognizes. ML01 covers the risk of manipulated inputs producing unintended model outputs.

### The experiment

I evaluated the frozen classifier under controlled changes in image quality. Each condition used the same 5,340 validation images, keeping the weights and labels unchanged. The clean images provided the reference score.

| Image condition | Accuracy | Change |
| --- | ---: | ---: |
| Clean | 97.66% | — |
| Half brightness | 97.70% | +0.04 pp |
| Gaussian blur | 96.59% | −1.07 pp |
| Clean + sharpening | 97.75% | +0.09 pp |
| Blur + sharpening | 97.04% | −0.62 pp |

![Validation accuracy under five image-quality conditions](images/ml01-image-quality.png)

### Findings

Blur produced 57 more classification errors overall compared with clean images. Halving brightness changed the total correct predictions by only two. The model's per-image contrast normalization may contribute to this relative resilience.

Sharpening produced 24 more correct predictions overall on blurred images, improving accuracy by 0.45 percentage points. This suggests that preprocessing can help under these particular conditions.

The experiment demonstrates sensitivity to image degradation and a limited recovery under the tested settings. It does not establish successful targeted evasion or performance in real-world driving conditions.

[View the ML01 experiment notebook](notebooks/02_input_manipulation.ipynb)
