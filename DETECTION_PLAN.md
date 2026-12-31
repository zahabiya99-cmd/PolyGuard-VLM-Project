# PolyGuard build plan

Target 10 focused sessions of 2–3 hours plus GPU time and independent annotation. Treat these as issue descriptions. Start the review UI with fixtures while training runs.

## 1 • Reproduce and audit

- [ ] 1. Push the clean baseline. Verify CI. Import the archive and reconcile decoded images, paired text labels and per-page counts. Inspect at least 12 overlays, covering small writing, print and mixed scripts. Stop on shifted coordinates.
- [ ] 2. Group near-duplicates and known common writers before finalizing the split. The helper rejects identical decoded pages only. If groups cross splits, move whole groups together, update both images and labels and the manifest, then check again. Keep about 70/15/15 by page. Record unknown writer overlap as a limitation. Freeze test pages before model selection. Split before cropping or augmentation.

## 2 • Train and label in parallel

- [ ] 3. Run the one-epoch check and baseline in README. Inspect missed small boxes and false positives on validation. Record weights, GPU, seed, wall time, peak memory and package versions.
- [ ] 4. Compare 960 against 1280 image size if memory permits. Hold the remaining settings constant. Choose using validation recall at IoU 0.5 with a prespecified precision floor (proposed 0.80). If neither qualifies, report it and inspect the errors. Save the chosen threshold and mAP50–95. Avoid mirrored writing.
- [ ] 5. Start with 10 validation pages. Before seeing predictions, have two readers proficient in the relevant scripts transcribe names per box. Resolve differences with a qualified reviewer. Keep unreadable entries partial, preserve original spelling and document exclusions. Use the existing ground_truth.csv format for page scoring and a private box-to-name table for crop diagnosis. Expand to all available held-out pages for the final evaluation. Never train on these labels.

## 3 • Test the central idea

- [ ] 6. Run A, full-page Gemini. Build B, predicted boxes with stable IDs, padded crops and the original page in one request. Extend the client and schema to accept multiple images and return box ID, literal name or null, and review reason. Keep unlocalized names visible for review. Validate IDs. Include crop hashes, detector version and settings in the cache key. Fall back to a flagged full-page review if no boxes are detected.
- [ ] 7. Compare A and B on identical pages with the same model version and normalization. Optional C uses human boxes on validation only to isolate detector errors. Compare exact name precision, recall, F1 and whole-page match. Count missing detections and API failures. Report partial exclusions and abstentions separately. Use fuzzy similarity only for error analysis. Show per-page wins and losses, latency and cost. Report counts beside rates. Do not claim improvement from a tiny pilot.

## 4 • Make review the demo

- [ ] 8. Build a local Streamlit screen. Left pane shows a zoomable page with numbered boxes. Right pane lists matching crops, literal text, status and editable transcription. Selecting a row highlights its source. Include Add missed name and Mark unreadable. Keep the model output unchanged alongside reviewer edits.
- [ ] 9. Add a comparison view for full page versus crops. Flag disagreements, missing evidence and unreadable text. Test blank, corrupt and rotated images, no detections, repeated names, API failure and export with unresolved rows. Export reviewed JSON with status and source coordinates. No automatic medication substitutions or medical recommendations.
- [ ] 10. Lock preprocessing, model and prompts. Run the held-out comparison once and publish aggregate metrics with denominators, three synthetic walkthrough cases, an architecture diagram, a model card, limitations and a 60-second recording. Audit Git history, rights to code and weights, and data privacy before going public.

## Release decisions

If annotations are delayed, ship v0.1 as a detector and region viewer with detection results only. If B loses, show why and keep the stronger reader. If recognition is the main bottleneck, collect separate training transcriptions, verify script coverage and compare a fine-tuned recognizer against the same frozen benchmark. Defer drug interactions, patient accounts and clinical claims.
