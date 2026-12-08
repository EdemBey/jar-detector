# 🫙 jar-detector

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/EdemBey/jar-detector/blob/main/jar_detector.ipynb)

Find jars, bottles, and flasks of any size in photos automatically — **no manual bounding boxes**, not even for training.

1. **Auto-label:** a zero-shot model (YOLO-World) finds objects from a text prompt.
2. **Train:** a small YOLO11 fine-tunes on those auto-labels for your specific jars/flasks.
3. **Automate:** drop new photos into `inbox/` → get annotated images, YOLO labels, crops, and `boxes.csv`.

## Quick start (Colab)

1. Click **Open in Colab** above → **Runtime → Change runtime type → T4 GPU**.
2. Click **Runtime → Run all** and allow Google Drive access.
3. If `My Drive/jar_detector/train/` is empty, a demo dataset (40 train + 6 inbox photos) is downloaded automatically from GitHub Releases so the notebook runs end-to-end immediately.

## Train on your own photos

In Google Drive under `My Drive/jar_detector/` (or `jar_detector_data/` when running locally):
- `train/` — replace the demo photos with 20–100 photos of your own jars/flasks
- `val/` — *(optional)* validation photos (20% of `train/` is used if empty)
- `inbox/` — drop new photos here for automatic annotation

Set `RETRAIN = True` in Settings and click **Run all** again. After training, leave `RETRAIN = False` — future **Run all** clicks will skip training and only annotate `inbox/`. Results land in `results/`:

| Path | Contents |
|---|---|
| `results/best.pt` | trained model |
| `results/annotated/` | photos with boxes drawn |
| `results/labels/` | YOLO-format `.txt` labels |
| `results/crops/` | lossless `.png` crop of each detected object (numbered left-to-right) |
| `results/boxes.csv` | all boxes sorted left-to-right (`x1, y1, x2, y2`, confidence) |
| `results/processed/` | originals moved out of `inbox/` |

## Without Colab

```bash
pip install ultralytics
yolo predict model=best.pt source=path/to/photos save_crop=True save_txt=True
```

Built with [Ultralytics](https://github.com/ultralytics/ultralytics).
