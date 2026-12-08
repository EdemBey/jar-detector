Output folder — populated automatically by `jar_detector.ipynb`:

- `best.pt` — trained model
- `annotated/` — photos with boxes drawn
- `labels/` — YOLO `.txt` labels
- `crops/` — lossless `.png` cropped detections (ordered left-to-right)
- `boxes.csv` — bounding box coordinates (`x1, y1, x2, y2`) and confidence, ordered left-to-right
- `processed/` — originals moved out of `inbox/`
