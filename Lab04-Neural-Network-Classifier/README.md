# Lab 04 — Chihuahua vs. Muffin Neural-Network Classifier

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/CeZa18/Cesar-Zaldivar-ComputerVision-ITAI1378/blob/main/Lab04-Neural-Network-Classifier/Lab04_CesarZaldivar_ITAI_1378.ipynb)

## Problem Statement
Chihuahuas and blueberry muffins can look surprisingly alike: round, tan shapes with dark spots. In this lab I built a neural network in PyTorch to tell them apart, as a first step into deep-learning image classification.

## Approach
1. Loaded the images and applied torchvision transforms (resize, convert to tensor, normalize).
2. Defined a fully connected neural network classifier. Not documented in the available course artifacts.
3. Trained with Not documented in the available course artifacts. for Not documented in the available course artifacts. epochs.
4. Evaluated on test images and inspected correct and incorrect predictions.

## Results
| Metric | Value |
|--------|-------|
| Test accuracy | Not documented in the available course artifacts. |
| Epochs | Not documented in the available course artifacts. |

![Sample predictions](results/sample_predictions.png)

## Key Findings
- Not documented in the available course artifacts.
- A fully connected network flattens the image and loses spatial information. This motivated the CNN in [Lab 05](../Lab05-Chihuahua-Muffin-CNN/README.md).

## Technologies Used
Python, PyTorch, torchvision, Pillow, Matplotlib, Google Colab.

## Dataset
- **Name / source:** Not documented in the available course artifacts.
- **License:** Not documented in the available course artifacts.
- **Loading:** Not documented in the available course artifacts.
- Images are not stored in this repository. This dataset is also used in Lab 05.

## How to Run
1. Click the **Open in Colab** badge above.
2. Follow the notebook's data-download cell. Not documented in the available course artifacts.
3. Select **Runtime → Run all**.

---
[← Back to course overview](../README.md)
