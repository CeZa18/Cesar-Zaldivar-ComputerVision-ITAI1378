# Lab 05 — Chihuahua vs. Muffin CNN

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/CeZa18/Cesar-Zaldivar-ComputerVision-ITAI1378/blob/main/Lab05-Chihuahua-Muffin-CNN/Lab05_CNN_Chihuahua_Muffin_CesarZaldivar_ITAI_1378.ipynb)

## Problem Statement
In Lab 04, a fully connected network classified Chihuahuas vs. muffins. In this lab I used a convolutional neural network (CNN), which keeps the image's spatial structure, to see how much it improves the result.

## Approach
1. Loaded and transformed the same Chihuahua/Muffin images used in Lab 04.
2. Built a CNN in PyTorch. Not documented in the available course artifacts.
3. Trained for Not documented in the available course artifacts. epochs, tracking loss and accuracy with tqdm progress bars.
4. Plotted training curves and visualized predictions.

## Results
| Model | Lab | Test Accuracy |
|-------|-----|---------------|
| Fully connected network | Lab 04 | Not documented in the available course artifacts. |
| **CNN** | **Lab 05** | Not documented in the available course artifacts. |

![Training curves](results/training_curves.png)
![Sample predictions](results/sample_predictions.png)

## Key Findings
- Convolution layers learn local patterns (edges, textures, the "eyes vs. blueberries") that a flattened network cannot see.
- Not documented in the available course artifacts.

## Technologies Used
Python, PyTorch, torchvision, NumPy, Pillow, Matplotlib, tqdm, Google Colab.

## Dataset
Same dataset as Lab 04. See [Lab 04 → Dataset](../Lab04-Neural-Network-Classifier/README.md#dataset) for the source, license, and loading steps.

## How to Run
1. Click the **Open in Colab** badge above.
2. Set **Runtime → Change runtime type → T4 GPU** for faster training.
3. Follow the notebook's data-download cell, then select **Runtime → Run all**.

---
[← Back to course overview](../README.md)
