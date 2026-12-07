# Lab 03 — Classical Computer Vision and Machine Learning

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/CeZa18/Cesar-Zaldivar-ComputerVision-ITAI1378/blob/main/Lab03-Classical-Computer-Vision/L03_A_ZaldivarCesar_ITAI_1378.ipynb)

## Problem Statement
Before deep learning, computer vision relied on hand-designed features. In this lab I compared classical feature extractors and machine-learning classifiers on a face-recognition task, and examined how well each approach generalizes to unseen images.

## Approach
- **Dataset:** Olivetti Faces (400 grayscale face images of 40 people), loaded with scikit-learn.
- **Features:** Histogram of Oriented Gradients (HOG) and Local Binary Patterns (LBP).
- **Classifiers:** Support Vector Machine (SVM) and Random Forest.
- Compared training vs. validation accuracy to check for overfitting.

## Results
| Features | Classifier | Validation Accuracy |
|----------|-----------|---------------------|
| HOG | SVM | **0.963** |
| HOG | Random Forest | 0.887 |
| LBP | SVM | Not documented in the available course artifacts. |
| LBP | Random Forest | Not documented in the available course artifacts. |

Not documented in the available course artifacts.

![Model comparison](results/accuracy_comparison.png)

## Key Findings
- HOG with SVM performed best. HOG captures the shape and edge structure of faces, and SVMs handle high-dimensional feature vectors well.
- High training accuracy does not guarantee good results on new images. The gap between training and validation scores showed which models were overfitting.
- Not documented in the available course artifacts.

## Technologies Used
Python, NumPy, Matplotlib, Seaborn, scikit-learn, scikit-image, OpenCV, Google Colab.

## Dataset
Olivetti Faces is a public dataset, downloaded automatically with [`sklearn.datasets.fetch_olivetti_faces()`](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_olivetti_faces.html). It is not stored in this repository.

## How to Run
1. Click the **Open in Colab** badge above.
2. Select **Runtime → Run all**. The dataset downloads automatically.

---
[← Back to course overview](../README.md)
