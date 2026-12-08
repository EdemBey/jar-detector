# 🫙 jar-detector

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/EdemBey/jar-detector/blob/main/jar_detector.ipynb)

Find jars and bottles in photos automatically — **no manual bounding boxes**, not even for training.

1. **Auto-label:** a zero-shot model (YOLO-World) finds jars from a text prompt.
2. **Train:** a small YOLO11 fine-tunes on those auto-labels for your specific jars.
3. **Automate:** drop new photos into a Google Drive folder → they get annotated (boxes, YOLO labels, crops, CSV).

## Quick start

1. Click **Open in Colab** above, then **Runtime → Change runtime type → T4 GPU** (no GPU available? it runs on CPU in a lighter mode).
2. In Google Drive, create `My Drive/jar_detector/` with:
   - `train/` — photos to train on
   - `val/` — photos to validate on (optional; 20% of `train` is used if empty)
   - `inbox/` — drop new photos here for automatic annotation
3. **Runtime → Run all**. All knobs (prompts, thresholds, epochs) live in the **Settings** cell. Results land in `My Drive/jar_detector/results/`.

## Run locally (VS Code / Jupyter / Anaconda)

```bash
git clone https://github.com/EdemBey/jar-detector && cd jar-detector
```

Open `jar_detector.ipynb`, pick a Python 3.9+ kernel and **Run All**. The first run creates `jar_detector_data/train`, `val` and `inbox` next to the notebook — put photos there and run again. Without an NVIDIA GPU (CPU or Apple Silicon) it uses a lighter mode automatically.

## Output

| Path | Contents |
|---|---|
| `results/best.pt` | trained model |
| `results/annotated/` | photos with boxes drawn |
| `results/labels/` | YOLO-format `.txt` labels |
| `results/crops/` | each detected jar cut out |
| `results/boxes.csv` | all boxes with pixel coordinates and confidence |
| `results/processed/` | originals moved out of `inbox/` |

## Without Colab

```bash
pip install ultralytics
yolo predict model=best.pt source=path/to/photos save_crop=True save_txt=True
```

Built with [Ultralytics](https://github.com/ultralytics/ultralytics).
