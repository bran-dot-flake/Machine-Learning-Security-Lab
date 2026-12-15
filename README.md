# Machine Learning Security Lab

A machine learning model learns patterns from data. Its reliability depends on the quality of that data, the integrity of its learned parameters, and the way its predictions are used.

This project uses a locally trained traffic sign classifier to explore the [OWASP Machine Learning Security Top 10](https://owasp.org/www-project-machine-learning-security-top-10/), a draft framework covering security risks across the ML lifecycle. Each experiment connects a category to a measured change or a security control. The notebooks contain the code, observations, and recorded outputs behind the findings.

## 01 — Building a baseline

Before testing the model's security, we need to understand how well it performs under normal conditions.

### Preparing the data

The [German Traffic Sign Recognition Benchmark (GTSRB)](https://github.com/houbensebastian/GermanTrafficSignBenchmarks) contains photographs of 43 types of traffic signs. I used the 26,640-image competition training archive and the separate official test set.

<img src="images/training-samples.png" alt="25 labeled photographs from the traffic sign training dataset" width="560">

Several frames can depict the same physical sign. I kept every sequence of photographs (a track) together when splitting the development data to prevent nearly identical views from appearing in both training and validation.

| Data split | Images | Tracks |
| --- | ---: | ---: |
| Training | 21,300 | 710 |
| Validation | 5,340 | 178 |
| Official test | 12,630 | — |

I resized each image to 32 × 32 RGB pixels and calculated normalization statistics using the training split alone. The [class distribution](images/class-distribution.png) also revealed a tenfold difference between the largest and smallest classes, making per-class metrics important.

### Training the model

I built a small convolutional neural network (CNN) in PyTorch. Three convolutional layers learn increasingly complex visual features, and the final classifier produces 43 scores, one for each sign category. The network has 176,835 trainable parameters.

![CNN architecture](images/baseline-architecture.png)

Training ran for 18 epochs using cross-entropy loss, the AdamW optimizer, and modest image augmentation. I selected epoch 18 because it had the lowest validation loss.

![Training and validation accuracy and loss](images/baseline-training.png)

### Evaluating the baseline

The model correctly classified **12,283 of 12,630 official test images (97.25%)**.

| Test metric | Result |
| --- | ---: |
| Accuracy | 97.25% |
| Macro precision | 95.98% |
| Macro recall | 96.55% |
| Macro F1 | 96.03% |

Macro metrics average across classes equally. The most frequent individual error was confusing General caution with Pedestrians (23 images). The [confusion matrix](images/baseline-confusion.png) shows how errors are distributed across the classes.

![Examples of correct and incorrect predictions](images/baseline-predictions.png)

The selected weights were saved locally and verified by reloading the checkpoint and comparing its outputs. This frozen model serves as the reference for the experiments.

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
