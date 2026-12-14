# Machine Learning Security Lab

## 01 — Preparing the traffic sign dataset

I explored 26,640 images from the German Traffic Sign Recognition Benchmark (GTSRB) competition training archive. Two features of the data shaped how I prepared the baseline. The same sign appears in multiple frames, and some sign classes appear far more often than others.

<img src="images/training-samples.png" alt="25 labeled traffic signs photographed at different distances and in different lighting" width="640">

### Keeping related frames together

A sequence of photos of the same physical sign is called a *track*. Splitting individual photos at random could put nearly identical frames in both training and validation, making performance on unfamiliar signs look better than it is.

I split the data by track and verified that **no track appeared in both sets**. I kept the official test set separate.

| Split | Images | Tracks |
| --- | ---: | ---: |
| Training | 21,300 | 710 |
| Validation | 5,340 | 178 |
| Official test | 12,630 | — |

### Class balance and image size

Across the 43 classes, the most common sign had **10 times as many images** as the least common one. Overall accuracy can hide poor performance on rare signs because those examples contribute less to the score.

<img src="images/class-distribution.png" alt="Image counts for all 43 traffic sign classes, sorted by frequency" width="720">

The [original images varied in size](images/original-dimensions.png). I resized each to 32 × 32 pixels and used only the training split to calculate the values for normalizing the red, green and blue channels.

[View the baseline notebook ↗](notebooks/01_baseline.ipynb)
