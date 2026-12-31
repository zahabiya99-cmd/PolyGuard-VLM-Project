# PolyGuard | Handwritten prescription review

Can showing a vision-language model a detected medicine name alongside its full page reduce transcription mistakes? This research prototype will compare both approaches and show reviewers the image evidence for each proposed name.

**Status** — Offline extraction CLI, evaluator, dataset preparation and tests available. Model training, live benchmarking and review UI pending. No clinical use, dosing advice or interaction clearance. Use only approved, de-identified research data. Public demos should use synthetic examples only.

## Prepare data

Get [Mendeley v2, DOI 10.17632/k62rfd23kz.2](https://data.mendeley.com/datasets/k62rfd23kz/2) by Dipto Saha, Sourav Debnath and Anirban Roy, CC BY 4.0. Use Download All and substitute your archive path below. The preparation step maps all medicine boxes to a single class and renames copies by pixel hash. Check class meanings first. No images are distributed here.

~~~powershell
.\.venv\Scripts\python.exe -m src.main download --archive "$HOME\Downloads\YOUR_DATASET.zip"
.\.venv\Scripts\python.exe -m src.main inspect
.\.venv\Scripts\python.exe -m src.prepare_detector
~~~

Check data/detector/manifest.csv against the source counts. Inspect empty labels and visually verify boxes before training. The seeded page split is provisional. See [roadmap](DETECTION_PLAN.md) for leakage checks. Prepare on the training machine so rx.yaml points to the correct absolute directory. Preserve the exact manifest and seed privately.

## Detector experiment

In a GPU environment from this folder, install the optional dependencies and run the following proposed experiments. These commands require access to pretrained weights. Run the smoke test first and inspect the batch previews. Set batch lower if needed.

~~~bash
python -m pip install -r requirements-detector.txt
yolo detect train model=yolo11n.pt data=data/detector/rx.yaml epochs=1 imgsz=960 batch=4 fliplr=0 mosaic=0 seed=42 project=runs name=smoke
yolo detect train model=yolo11n.pt data=data/detector/rx.yaml epochs=40 patience=8 imgsz=960 batch=4 fliplr=0 mosaic=0 seed=42 project=runs name=baseline
python -m pip freeze > runs/environment.txt
~~~

Reserve the test command for the locked final model. Use the actual path printed during training.

~~~bash
yolo detect val model=runs/baseline/weights/best.pt data=data/detector/rx.yaml split=test imgsz=960
~~~

See [extraction CLI](EXTRACTION.md) for Gemini setup, annotations, caching and evaluation. No key is needed for detector training. Verify permission for third-party processing before sending any images. Use separate data directories for validation and test with matching relative annotation paths. Never use the default all-page batch to tune prompts. Keep outputs private.
