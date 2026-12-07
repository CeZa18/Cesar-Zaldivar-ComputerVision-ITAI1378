# Lab 06 — Object Detection and Image Segmentation

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/CeZa18/Cesar-Zaldivar-ComputerVision-ITAI1378/blob/main/Lab06-Detection-and-Segmentation/Lab_06_CesarZaldivar_ITAI_1378_Detection_and_Segmentation_2026.ipynb)

## Problem Statement
Classification answers "what is in this image?" Detection and segmentation go further: **where** is each object, and **which exact pixels** belong to it? In this lab I compared both approaches using pretrained models.

## Approach
- **Object detection:** ran a pretrained YOLO model (Not documented in the available course artifacts.) to draw bounding boxes with class labels and confidence scores.
- **Segmentation:** ran SAM (Not documented in the available course artifacts.) to produce pixel-level object masks.
- Studied the evaluation concepts behind detection: **IoU** (box overlap), **precision**, **recall**, and **mAP**.
- Answered reflection questions comparing the two approaches.

## Results
| Detection (YOLO) | Segmentation (SAM) |
|---|---|
| ![Detection result](results/detection_example.png) | ![Segmentation result](results/segmentation_example.png) |

Not documented in the available course artifacts.

## Key Findings
- Detection is fast and good for counting objects. Segmentation is slower but gives exact shapes.
- Not documented in the available course artifacts.
- **Connection to my final project:** this lab was where Easy Pantry started. Counting pantry items needs boxes, not pixel masks, so I chose YOLO detection for the [final project](../Final-Project-Easy-Pantry/README.md).

## Technologies Used
Python, Ultralytics YOLO and SAM, NumPy, Pillow, Matplotlib, Google Colab.

## Data
Not documented in the available course artifacts. Model weights download automatically and are not stored in this repository.

## How to Run
1. Click the **Open in Colab** badge above.
2. Set **Runtime → Change runtime type → T4 GPU**.
3. Select **Runtime → Run all**. The model weights download on first run.

---
[← Back to course overview](../README.md)
