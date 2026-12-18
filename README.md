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
| [ML09: Output Integrity](#ml09-output-integrity) | Examining how altered model results mislead the system that uses them |
| [ML10: Model Poisoning](#ml10-model-poisoning) | Examining how tampering with a trained model's weights plants hidden behavior |
| [Key Findings](#key-findings) | What the experiments showed |
| [Skills Demonstrated](#skills-demonstrated) | Skills practiced in this lab |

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

A model usually fits the examples it trained on a little more tightly than examples it has never seen, so its confidence can give away which is which. This difference can appear in its confidence scores or prediction loss, giving an attacker a way to estimate whether a candidate record was used during training.

### Demonstrating the risk

I first tested the normally trained baseline. The attacker provides an image and its correct label, queries the model, and measures the prediction loss. Images with unusually low loss are guessed to be training members. I compared 5,000 images used during training with 5,340 held-out images. The attack achieved an AUC of 0.546 and balanced accuracy of 54.76%, showing that the baseline leaked a small amount of membership information.

To test whether memorization affects this leakage, I trained the same CNN architecture using only 5% of the available training images. This was a controlled stress test designed to make each training example more influential. I then repeated the same membership attack.

![Loss distributions for training and held-out images](images/ml04-loss-distribution.png)

| Training condition | Purpose | Attack AUC | Balanced accuracy |
| --- | --- | ---: | ---: |
| Full training set | Normal baseline | 0.546 | 54.76% |
| 5% training set | Memorization stress test | 0.649 | 60.80% |

> An AUC of 0.5 represents random guessing. Higher values indicate that the attack is more successful at separating training members from held-out images.

### Findings

The attack found only a small membership signal in the baseline model. Its balanced accuracy was 54.76%, giving the attacker a limited advantage over random guessing. Because this model was trained on public traffic sign images, determining whether a particular image belonged to its training set has little practical impact. The experiment still demonstrates the underlying ML04 risk. A model's outputs can reveal information about the records it was trained on, even when the training dataset itself is unavailable. With more memorization by training the CNN on less data, the greater this risk is (the attack AUC increased from 0.546 to 0.649 through the 5% training set).

This becomes more serious when membership itself reveals sensitive information. Confirming that someone's record appeared in a model trained something like, say, cancer patients, could suggest a medical condition. Likewise membership in a fraud-detection dataset could suggest that an account or transaction was investigated. A model trained on mental-health records could expose that someone received treatment, and so on. The attacker does not need to extract the complete training example for the result to cause harm. Confirming that a record was present may be sensitive on its own, especially when combined with other information about the person.

> [!TIP]
> **Mitigation:** Reduce memorization through sufficient training data and regularization, and avoid returning detailed confidence scores when an application does not require them. Differential privacy can further limit how much any individual record influences a model trained on sensitive data.

[See the membership inference notebook](notebooks/04_membership_inference.ipynb)

## ML09: Output Integrity

### The risk

> [OWASP ML09](https://owasp.org/www-project-machine-learning-security-top-10/docs/ML09_2023-Output_Integrity_Attack) describes an attacker altering a model's output to change its behavior or harm the system that relies on it. One example is a diagnosis model whose results are changed before they reach the clinician, leading to the wrong treatment.

A model's prediction usually has to travel through an API, queue, proxy, or client application before anything acts on it. If an attacker gains access to that path, they may be able to replace a correct prediction without modifying the model or its input. The model can work exactly as intended while the rest of the system receives a result it never produced.

In our traffic sign system, with an output integrity attack, the CNN may correctly identify a Stop sign, but an attacker could change the result to something completely unintented, like the Speed limit of 80 km/h.

### Demonstrating the risk

I ran the baseline that sends one JSON result per image. Each result contained the predicted sign, confidence, sequence number, and hash identifying the image. I then placed a simulated attacker between the service and its consumer. Whenever the model predicted Stop, the attacker changed the result to the Speed limit of 80 km/h and supplied a believable confidence value, with image and model itself remaining unchanged.

I tested this attack on 6,315 images containing 136 Stop signs and changed 5%, 25%, and 100% of the Stop results.

![What the consumer received under each output manipulation condition](images/ml09-consumer-view.png)

| Attack | Stop results changed | Stop signs shown as Stop | Overall accuracy |
| --- | ---: | ---: | ---: |
| None | 0 | 136 | 97.43% |
| Rewrite 5% | 7 | 129 | 97.32% |
| Rewrite 25% | 34 | 102 | 96.90% |
| Rewrite 100% | 136 | 0 | 95.28% |

> The CNN continued to predict the Stop signs correctly. The table shows what the consumer received after the attacker changed the results.

### Findings

The attack successfully changed the behavior of the system without changing the model itself. When every Stop result was rewritten, the consumer was told that all 136 signs were Speed limit 80 km/h signs. Each modified message still contained a valid class, confidence value, and JSON structure, so normal format validation accepted it. The model checkpoint retained its original hash, and running the images through it again reproduced the correct Stop predictions, showing that the problem existed after inference.

Overall accuracy also hid much of the impact. Removing every Stop result only reduced accuracy from 97.43% to 95.28%. Output monitoring detected the complete rewrite, but the smaller attacks remained within the normal variation of the prediction stream. A small number of manipulated results could therefore avoid an alert while still affecting important individual decisions.

This is what makes output integrity an ML security risk. An attacker does not always need to compromise the model, alter its training data, or manipulate its inputs. Changing the result after it leaves the model may be enough to influence the final decision. In another system, the same weakness could change a malicious-file verdict to benign, alter a fraud score, or replace the result of a medical diagnosis.

> [!TIP]
> **Mitigation:** Sign each result together with the request it answers, and verify it on the consumer side. Add TLS between the service and consumer, keep a tamper-evident log of results, and monitor outputs as an additional check, since monitoring alone missed the smaller attacks.

[See the output integrity notebook](notebooks/05_output_integrity.ipynb)

## ML10: Model Poisoning

### The risk

> [OWASP ML10](https://owasp.org/www-project-machine-learning-security-top-10/docs/ML10_2023-Model_Poisoning) describes an attacker manipulating a model's parameters directly so that it behaves in a way its owner never intended. One example is a face recognition model whose weights are edited so it misidentifies particular people.

If an attacker can replace a trusted checkpoint with a modified one, anyone who loads it also loads the attacker's changes. The model may continue performing normally during standard testing, while containing hidden behavior that activates only under specific conditions. This differs from ML02, where the victim's training data was poisoned before the model was trained. In ML10, the victim's training process is already complete. The attacker changes the trained model itself and then distributes the modified checkpoint.

### Demonstrating the risk

I started with the verified baseline checkpoint and created a tampered version. The simulated attacker fine-tuned its weights using public traffic sign images, adding the same magenta-and-white sticker from ML02 to 2% of them and labeling those images Speed limit 80 km/h. This fine-tuning changed the parameters inside the checkpoint so that the sticker became associated with the attacker's chosen class. The modified model was then saved with the same architecture, keys, and file structure as the original checkpoint. It loaded successfully using the same code as the baseline.

As a control, I also fine-tuned the baseline on the same public images without adding stickers.

![Original, control, and tampered checkpoints compared on normal accuracy and sticker success](images/ml10-tampered-checkpoint.png)

| Model received by the victim | Normal test accuracy | Stickered signs classified as 80 km/h |
| --- | ---: | ---: |
| Original baseline | 97.25% | 0.44% |
| Benign fine-tune | 97.14% | 0.46% |
| Tampered checkpoint | 96.71% | 99.92% |

### Findings

The tampered checkpoint classified **99.92% of stickered test signs as Speed limit 80 km/h**, compared with 0.44% for the original model. The backdoor was now stored inside the model's learned parameters and remained active whenever the trigger appeared. Normal test accuracy only fell from 97.25% to 96.71%. A victim checking the model on ordinary images could reasonably believe it was functioning correctly. The checkpoint also used the expected architecture and file structure, so it loaded without producing an error or requiring changes to the application.

This demonstrates the ML10 risk in our classifier. An attacker who can replace a model file can distribute new behavior through its weights while preserving most of its expected performance. In another application, a poisoned model could classify selected malware as benign, approve specially prepared fraudulent documents, or misidentify a person when a particular trigger is present.

> [!TIP]
> **Mitigation:** Verify every checkpoint against a hash or signature obtained from a separate trusted channel as part of the loading code, restrict who can write to model storage, and record where a model came from. Do not rely on accuracy alone to show that a model is safe to use.

[See the model poisoning notebook](notebooks/06_model_poisoning.ipynb)

## Key Findings

- Machine learning security covers the entire model lifecycle, including its inputs, training data, learned weights, predictions, and the systems that use them.
- Small, targeted manipulations can create major attacker-controlled behavior while the model continues performing normally on clean data.
- Overall accuracy is insufficient for evaluating security because it can hide backdoors, class-specific failures, privacy leakage, and altered predictions.
- A model can expose sensitive information or cause harmful decisions even when its training and normal predictions appear correct.
- ML systems need security controls alongside performance testing, including trusted data provenance, limited output exposure, authenticated predictions, access controls, and verified model checkpoints.

## Skills Demonstrated

- Machine learning security
- PyTorch model development and evaluation
- Adversarial attack simulation (input manipulation, data poisoning, backdoors, model tampering)
- Membership inference analysis
- Integrity controls (SHA-256, HMAC signing, hash-chained logs)
- Experiment design with controls and baselines
- Python, pandas, scikit-learn and Matplotlib
