# Final Project - Easy Pantry

Easy Pantry is a computer-vision project that turns a pantry photo into a
structured inventory. Its detector finds supported pantry products and
produces counts; Google Gemini is used as a grounded interpretation layer
and does not replace detector-generated quantities.

## Project repository

The implementation, final notebook, presentation, dataset documentation,
and evaluation artifacts are maintained separately in
[CeZa18/easy-pantry-cv](https://github.com/CeZa18/easy-pantry-cv). That
repository has not been merged into or modified as part of this portfolio
reorganization.

## Verified project summary

- **Detector:** frozen YOLO11n EXP-002
- **Classes:** `beverage_container`, `pasta_box`, and `snack_bag`
- **Dataset:** Easy Pantry Dataset V1.05, prepared with Roboflow; 262 train,
  10 validation, and 13 test images
- **Held-out test:** precision 0.706, recall 0.791, mAP50 0.758, and
  mAP50-95 0.516
- **Target:** the original mAP50 target was 0.85 and was not met

See the separate project's
[README](https://github.com/CeZa18/easy-pantry-cv#readme),
[dataset documentation](https://github.com/CeZa18/easy-pantry-cv/blob/main/data/README.md),
and [results](results/README.md) for its source artifacts.
