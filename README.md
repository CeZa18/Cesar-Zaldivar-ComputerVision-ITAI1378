# ITAI 1378 Computer Vision

Course notebooks and project documentation for ITAI 1378 Computer Vision.
Each lab folder contains its canonical notebook, a lab-specific README, and
a `results/` folder for exported artifacts when needed.

## Labs

| Folder | Focus |
|---|---|
| [Lab 02 - Image Processing](Lab02-Image-Processing/README.md) | Image representations, filtering, histograms, transforms, and thresholding |
| [Lab 03 - Classical Computer Vision](Lab03-Classical-Computer-Vision/README.md) | Olivetti Faces, feature extraction, classical classifiers, and overfitting |
| [Lab 04 - Neural Network Classifier](Lab04-Neural-Network-Classifier/README.md) | Training and evaluating a neural image classifier |
| [Lab 05 - Chihuahua or Muffin CNN](Lab05-Chihuahua-Muffin-CNN/README.md) | A CNN for Chihuahua-versus-muffin image classification |
| [Lab 06 - Detection and Segmentation](Lab06-Detection-and-Segmentation/README.md) | YOLO detection, instance segmentation, and SAM 2 |
| [Lab 08 - Vision Transformers and VLMs](Lab08-Vision-Transformers-and-VLMs/README.md) | Vision Transformer patches and image-to-text tasks with a VLM |
| [Final Project - Easy Pantry](Final-Project-Easy-Pantry/README.md) | Pantry inventory detection and grounded image interpretation |

## Using the notebooks

Open a notebook in Jupyter or Google Colab and run its cells in order. Some
notebooks install packages, download sample inputs, or expect dataset files
that are not stored in this portfolio; see the relevant lab README before
running them. Saved notebook outputs are retained where they were part of the
canonical notebook.

## Data and generated artifacts

Datasets, downloaded images, model weights, and generated training runs are
not included. The root `.gitignore` excludes common local dataset layouts and
model artifacts; dataset notes and source links live with the relevant lab.
The Easy Pantry implementation and its evaluation artifacts remain in the
[separate Easy Pantry repository](https://github.com/CeZa18/easy-pantry-cv).
