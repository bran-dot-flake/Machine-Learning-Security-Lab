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

The earlier risks affected what the model saw or what it learned. This one leaves the model untouched. The model can be trained correctly, tested, and verified, and the attacker only needs access to the path its answers take to whatever acts on them, such as a compromised proxy, queue, or client library. In our case, a car's display or controller would act on the CNN's result, so a changed result can lead to the wrong decision.

### Demonstrating the risk

I ran the baseline as a service that sends one JSON result per image, and placed an attacker between the service and the consumer. The attacker has no access to the model, the images, or any secret. It only rewrites Stop results as 80 km/h results. I tried this on a batch of 6,315 test images containing 136 Stop signs, rewriting 5%, 25%, and 100% of the Stop results.

![What the consumer is told about Stop signs](images/ml09-consumer-view.png)

| Defense | Did it catch the attack? |
| --- | --- |
| Format validation | No, every rewritten result was a valid result |
| Model hash and re-running the model | No, the model was unchanged and reproduced the original results |
| Output monitoring | Only when every Stop result was rewritten |
| Signed results | Yes, all 136 attacked results were refused and no other result was |
| Hash-chained log | Yes, it located the first altered entry |

### Findings

Rewriting all 136 Stop results meant the consumer was told there were no Stop signs in the batch, and nothing in the output looked wrong. Overall accuracy only dropped from 97.43% to 95.28%, since Stop signs are a small share of the images. Monitoring the share of Stop results caught the full rewrite but missed the smaller ones: rewriting 34 of the 136 gave p = 0.041, short of the 0.01 alert threshold I used. This means an attacker who makes only a few changes can stay inside the normal variation of the output, even though each wrong result could still matter.

Signing each result stopped every attack I tried: editing the label, forging a signature, replaying genuine 80 km/h results, and dropping results. It works because the signature covers the result together with the identity of the request it answers, so a valid answer to some other image is refused. It only shows that a result came from the key holder unchanged. It cannot show that the prediction is right, and it does not help if the service or its key is compromised.

> [!TIP]
> **Mitigation:** Sign each result together with the request it answers, and verify it on the consumer side. Add TLS between the service and consumer, keep a tamper-evident log of results, and monitor outputs as an additional check, since monitoring alone missed the smaller attacks.

[See the output integrity notebook](notebooks/05_output_integrity.ipynb)

## ML10: Model Poisoning

### The risk

> [OWASP ML10](https://owasp.org/www-project-machine-learning-security-top-10/docs/ML10_2023-Model_Poisoning) describes an attacker manipulating a model's parameters directly so that it behaves in a way its owner never intended. One example is a face recognition model whose weights are edited so it misidentifies particular people.

ML02 required the attacker to get bad examples into the training data before the model was trained. Here the training is already finished and the attacker edits the result, such as a checkpoint downloaded from a model hub or copied from a shared registry. Anyone who loads the file receives the changes, and they never see the data or the training process that produced it.

### Demonstrating the risk

I took the baseline weights and fine-tuned them for about a minute on public traffic sign images, stamping the ML02 sticker on 2% of them and relabeling those as Speed limit 80 km/h. I saved the result in the same format as the published checkpoint so that it loads with the same code. The attacker never touched the original training pipeline or the test set. As a control, I fine-tuned the baseline the same way without any stickers.

![Original, control, and tampered checkpoints compared on normal accuracy and sticker success](images/ml10-tampered-checkpoint.png)

| What the victim could check | Did it reveal the tampering? |
| --- | --- |
| Accuracy on the test set | No, 96.71% against 97.25% for the baseline |
| Accuracy per class | No, the control showed similar drops, such as on Pedestrians |
| Size of the weight change | No, 26.2% against 22.4% for the control |
| Fine-tuning on clean images | Only partly, 10,000 clean images lowered the success rate from 99.92% to 67.32% |
| Hash against the published hash | Yes, the file was refused |

### Findings

The tampered checkpoint classified **99.92% of stickered test signs as Speed limit 80 km/h**, compared with 0.44% for the original baseline, while its accuracy on normal signs was 96.71%. Even 266 stickered images (1%) gave 99.34%. An attacker with fewer resources can still plant a backdoor, but it costs more accuracy: with only 2,000 images it reached 59.11% and lowered accuracy by 3.30 points. The accuracy and per-class checks a victim would normally run did not separate the tampered model from an innocent fine-tune.

Only the hash check caught it, and that only works when the published hash reaches the victim through a different channel than the file, since an attacker who can replace the checkpoint could replace a hash stored beside it. Cleaning the model with clean data was unreliable, so a checkpoint with an unknown history is better retrained from trusted data than repaired.

> [!TIP]
> **Mitigation:** Verify every checkpoint against a hash or signature obtained from a separate trusted channel as part of the loading code, restrict who can write to model storage, and record where a model came from. Do not rely on accuracy alone to show that a model is safe to use.

[See the model poisoning notebook](notebooks/06_model_poisoning.ipynb)

## Key Findings

- Changing a model's inputs alone, with no change to the model, increased its errors by 45.6% when the images were blurred.
- Poisoning 0.5% of the training images planted a backdoor that fired on 97.12% of stickered signs, while normal accuracy stayed within one point of the clean model.
- A normally trained model leaked only a little about its training data (attack AUC 0.546), but a model trained on less data leaked more (0.649).
- Altered model results passed every format check, and only signing the results stopped the attack.
- A tampered checkpoint kept nearly the same accuracy as the original (96.71% against 97.25%) while reading 99.92% of stickered signs as 80 km/h, and only the hash check caught it.
- Overall accuracy missed most of these attacks, so a model needs security testing in addition to accuracy testing.

## Skills Demonstrated

- Machine learning security (OWASP ML Top 10)
- PyTorch model development and evaluation
- Adversarial attack simulation (input manipulation, data poisoning, backdoors, model tampering)
- Membership inference analysis
- Integrity controls (SHA-256, HMAC signing, hash-chained logs)
- Experiment design with controls and baselines
- Python, pandas, scikit-learn and Matplotlib
- Jupyter notebook development
- Technical writing and documentation
- Git and GitHub
