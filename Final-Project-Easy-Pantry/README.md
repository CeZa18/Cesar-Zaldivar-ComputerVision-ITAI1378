# Final Project — Easy Pantry

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/CeZa18/Cesar-Zaldivar-ComputerVision-ITAI1378/blob/main/Final-Project-Easy-Pantry/FP_Cesar_Zaldivar_ITAI1378.ipynb)

🎥 [Presentation video](https://youtu.be/d39uigbRrx0) · 🎬 [Demo video:](https://youtu.be/L6lIT42DZiU?si=8-3ZMjli1Qoq-z3v) · 💻 [Full project repository](https://github.com/CeZa18/easy-pantry-cv)

## Problem Statement
Households often lose track of what is in their pantry. That leads to duplicate purchases, forgotten ingredients, food waste, and less efficient grocery trips. Easy Pantry helps families and home cooks see what they already have from a single phone photo.

## Approach
1. **Detect:** A custom-trained **YOLO11n** object detector locates pantry products in a photo.
2. **Count:** Detections are grouped by class and converted into inventory counts.
3. **Explain:** Google **Gemini** turns the detection results into a readable inventory summary, grounded only in what the detector found.

**Final classes:** `beverage_container`, `pasta_box`, `snack_bag`

I started with a pretrained YOLO11 model to get a working detection pipeline. The pretrained model does not know my project-specific classes, so I then fine-tuned it on my own labeled pantry dataset.

## Project Evolution
| | Midterm Plan | Final Version |
|---|---|---|
| Classes | `pasta_box`, `snack_bag`, `soda_can` | `beverage_container`, `pasta_box`, `snack_bag` |
| Model | Pretrained YOLO11, optional transfer learning | Fine-tuned YOLO11n (experiment EXP-002) |
| Data | ~100 personal pantry photos + optional Roboflow | Easy Pantry dataset V1.05 |
| Output | Inventory counts | Inventory counts + Gemini summary |

**Why `soda_can` became `beverage_container`:** Not documented in the available course artifacts.

## Results
Held-out test set for **EXP-002** on **Easy Pantry V1.05** (13 images, 40 object instances):

| Metric | Result | Target |
|--------|--------|--------|
| Precision | 0.706 | — |
| Recall | 0.791 | — |
| mAP50 | **0.758** | ≥ 0.85 |
| mAP50-95 | 0.516 | — |
| Speed per image | Not documented in the available course artifacts. | < 1 second |

![Sample detections](results/sample_detections.png)

The model did not reach the 0.85 mAP50 target, but it reached 0.758 with a small dataset. `pasta_box` was the strongest class on the final test set.

## Key Findings
- I chose EXP-002 because it gave the best balance of accuracy and development effort among my experiments. Not documented in the available course artifacts.
- `pasta_box` performed best, likely because boxes have consistent shapes and clear labels. Not documented in the available course artifacts.
- **Data matters most:** the test set had only 13 images and 40 instances. More images and more examples per class are the clearest path to the 0.85 target.
- Moving from a pretrained model to fine-tuning showed me that general detectors need custom training for specialized classes.

## Limitations and Future Work
- Small dataset and test set, so results can change a lot between runs.
- Next steps: collect more varied pantry photos (lighting, angles, clutter), add classes, train longer, and measure speed per image.
- **Future feature:** suggest recipes based on the detected items.

## Dataset
- **Source:** Personal pantry photos Not documented in the available course artifacts.
- **Labeling:** Not documented in the available course artifacts.
- **Version:** Easy Pantry V1.05
- **Size / license:** Not documented in the available course artifacts.

## Technologies Used
Python, Ultralytics YOLO11, PyTorch, Roboflow, OpenCV, Pillow, Matplotlib, Google Gemini API, Google Colab.

## How to Run
1. Click the **Open in Colab** badge above.
2. Set **Runtime → Change runtime type → T4 GPU**.
3. Add your Gemini API key in **Colab Secrets** (🔑 icon in the left sidebar) as `GEMINI_API_KEY`. Not documented in the available course artifacts. Never paste the key directly into the notebook.
4. Run all cells in order. Not documented in the available course artifacts.

## Documentation
- 📊 [Midterm presentation slides](docs/L06_CesarZaldivar_ITAI_1378_Easy_Pantry.pdf)
- 🤖 [AI usage log](docs/AI_usage_log.md)

---
[← Back to course overview](../README.md)
