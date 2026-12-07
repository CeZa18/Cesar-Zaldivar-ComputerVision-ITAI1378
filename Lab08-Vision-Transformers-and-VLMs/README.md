# Lab 08 — Vision Transformers and Vision-Language Models

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/CeZa18/Cesar-Zaldivar-ComputerVision-ITAI1378/blob/main/Lab08-Vision-Transformers-and-VLMs/L08_Zaldivar_Cesar_ITAI1378.ipynb)

## Problem Statement
Vision-language models (VLMs) can describe images and answer questions about them in plain English. But how reliable are those answers? In this lab I explored how Vision Transformers "see" an image and tested when a VLM's responses can be trusted.

## Approach
- Split images into patches and visualized them to understand how Vision Transformers process an image.
- Used **SmolVLM** through Hugging Face Transformers to:
  - describe images,
  - answer visual questions,
  - compare responses to different wordings of the same prompt.
- Checked each response against the actual image.

## Results
Example from the notebook:

| Image | Question | SmolVLM Answer | Correct? |
|-------|----------|----------------|----------|
| Not documented in the available course artifacts. | Not documented in the available course artifacts. | Not documented in the available course artifacts. | Not documented in the available course artifacts. |

![Patch visualization](results/patch_grid.png)

## Key Findings
- **Prompt sensitivity:** small changes in wording can change the model's answer.
- **Unsupported inferences:** the model sometimes states details that are not in the image.
- **Verify before trusting:** VLM descriptions should always be checked against the image, especially for important decisions. I applied the same idea in Easy Pantry by grounding Gemini's summary in detector output.

## Technologies Used
Python, PyTorch, Hugging Face Transformers (SmolVLM), Pillow, Matplotlib, Google Colab.

## Data
Not documented in the available course artifacts. The SmolVLM model downloads from Hugging Face on first run and is not stored in this repository.

## How to Run
1. Click the **Open in Colab** badge above.
2. Set **Runtime → Change runtime type → T4 GPU** (recommended in the notebook).
3. Select **Runtime → Run all**. The first run downloads the model, which can take a few minutes.

---
[← Back to course overview](../README.md)
