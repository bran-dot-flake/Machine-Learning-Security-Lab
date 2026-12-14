# Machine Learning Security Lab

How reliably can a neural network recognize traffic signs, and what happens when the data it relies on changes?

I'm building a traffic sign classifier in PyTorch. Once I have a baseline, I'll use it to measure changes in model behavior and map each experiment to the [OWASP Machine Learning Security Top 10](https://owasp.org/www-project-machine-learning-security-top-10/).

**Data preparation is complete.** Next I'll build and train the first convolutional neural network (CNN).

## Preparing the baseline

[Open the notebook with code and results](notebooks/01_baseline.ipynb)

The German Traffic Sign Recognition Benchmark (GTSRB) contains 43 sign classes. These 25 training images show how much the lighting, distance and viewing angle can vary.

<img src="images/training-samples.png" alt="Grid of 25 labeled traffic sign photographs from the training archive" width="640">

### Keeping related images together

Several frames can show the same physical sign. If neighboring frames landed in different splits, the model could get credit for recognizing a sign it had already seen. I kept each sequence of frames (a track) together and checked that **zero tracks overlap** between training and validation.

| Split | Images | Tracks | Purpose |
| --- | ---: | ---: | --- |
| Training | 21,300 | 710 | Learn the model weights |
| Validation | 5,340 | 178 | Compare model settings |
| Official test | 12,630 | — | Measure final performance |

This run uses the 26,640-image competition training archive downloaded by Torchvision 0.25.0. The official test set is separate.

### What the model will see

I resized the [original images](images/original-dimensions.png) to 32 × 32 pixels and calculated the RGB normalization values from the training split alone. Each full batch contains 32 images.

The [most common class](images/class-distribution.png) has ten times as many images as the least common one. Alongside overall accuracy, I'll check recall for each class to see which signs the model misses.

## Run the notebook

From the project root in Windows PowerShell with Python 3.11 installed, run the following commands. The first notebook run downloads GTSRB into `data/`.

```powershell
$lab = "$env:LOCALAPPDATA\MLLab\ml-security"
py -3.11 -m venv $lab
& "$lab\Scripts\python.exe" -m pip install -r requirements.txt
& "$lab\Scripts\python.exe" -m ipykernel install --user --name ml-security --display-name "ML Security Lab"
& "$lab\Scripts\python.exe" -m jupyter lab notebooks/01_baseline.ipynb
```

Select **ML Security Lab** and run the cells in order. The last cell checks batch shapes and split sizes. The [lock file](requirements-lock.txt) records the Windows CPU environment used for this run.
