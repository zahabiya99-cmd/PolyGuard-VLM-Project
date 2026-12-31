# PolyGuard
Handwritten prescription research prototype • Python 3.12 • React • FastAPI

## What works
- RxHandBD v3 importer and TrOCR word recognition training CLI. No bundled weights.
- YOLO data preparation for medicine regions, plus the original Gemini extraction and evaluation CLI.
- A separate local doctor/patient demonstration using fictional product names, a four-item lookup, a simulated interaction and duplicate ingredient flags. The toggle previews both views, with no authentication or secure patient accounts. No clinical use.

## Windows quick start
Open this folder in VS Code. Run from PowerShell.

~~~powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m unittest discover -s tests
.\.venv\Scripts\python.exe -m uvicorn backend.main:app --reload
~~~

Leave the API running. Open a second terminal at the same root with Node 22.12+ and npm installed.

~~~powershell
cd frontend
npm.cmd ci
npm.cmd run dev
~~~

Open the local URL printed by Vite. Confirm the three sample products, then switch to Patient. Changing any product invalidates the previous confirmation. Try Unreadable to see the blocked state. The original extractor is separate and optional. See EXTRACTION.md. Do not send real patient records to hosted services.

## First GitHub push
Create a blank private repository. Do not initialize any files on GitHub. Run at the project root, replacing YOUR_USERNAME. Check the staged list for private files before committing.

~~~powershell
git init -b main
git add .
git diff --cached --name-only
git commit -m "Start PolyGuard handwriting training and review demo"
git remote add origin https://github.com/YOUR_USERNAME/polyguard.git
git push -u origin main
~~~

## GPU path
Open notebooks/01_Handwriting.ipynb in Google Colab. Select a GPU and upload the original PolyGuard-v2.zip when prompted by the first code cell. Run from the top in order. The notebook uses the starter snapshot, not future GitHub commits. To use later edits, zip the updated polyguard folder with the same structure, excluding all data, secrets, dependencies, outputs and weights. The first full baseline and fit write to your Google Drive. If interrupted, the last completed best epoch can be used as --model in a fresh run, which resets the optimizer.

## Codex or terminal path
Use a Python 3.12 environment. On Windows substitute .\.venv\Scripts\python.exe for python. On GPU hosts use a compatible CUDA build of PyTorch 2.6+ from https://pytorch.org/get-started/locally/ . On a CPU the following smoke check is sufficient. You need internet for packages, data and initial model download. No Gemini key needed.

~~~bash
python -m pip install "torch>=2.6,<3" -r requirements-training.txt
python -c "import torch; print(torch.__version__, torch.cuda.is_available())"
python -m training.prepare
python -m training.train smoke
~~~

If the automatic download fails, get Download All or RxHandBD-ML.zip from the source below and use python -m training.prepare --archive "PATH_TO_ZIP". Use the default data/rx once, then reuse it. Smoke uses two training and two validation images. Each output path must be new. For example, rerun with --out runs/smoke2. If the environment is offline, predownload the model and pass --model with its local folder. Review the audit before training.

~~~bash
python -m training.train baseline
python -m training.train fit --batch 4 --epochs 3
python -m training.train predict --model runs/fit/best --image "PATH_TO_ONE_WORD_CROP"
~~~

Baseline and fit use identical validation data. Compare runs/baseline/metrics.jsonl with runs/fit/metrics.jsonl. Lower CER (total character edits / reference characters) and higher exact fraction are better. CER can exceed 1. Preserve case. Select the lowest validation CER checkpoint. Only after locking the design, evaluate once with python -m training.train test --model runs/fit/best. Training uses seed 42 with no guarantee of bitwise GPU reproducibility.

## Data and limitations
Md Masudul Islam, RxHandBD v3, [Mendeley Data](https://data.mendeley.com/datasets/dsb5r6vskg/3), DOI 10.17632/dsb5r6vskg.3, CC BY 4.0. No dataset distributed. The importer renames local copies by pixel hash, removes pixel duplicates with test priority and creates a fixed validation subset from Train. Verified v3 counts 4,017 train / 446 validation / 1,115 test. No writer IDs in the two label CSVs. These counts establish neither writer separation nor transcript correctness. Pretrained model [Microsoft TrOCR small handwritten](https://huggingface.co/microsoft/trocr-small-handwritten). Model output is unverified text. Word recognition alone does not read full prescriptions.

## Next milestones
1. Capture validation baseline and fine-tuning curves, audit label errors and unseen words.
2. Use DETECTION.md for YOLO experiments. Connect region crops to TrOCR and retain coordinates and original text. Benchmark separately on manually transcribed pages. DETECTION_PLAN.md describes the optional comparison against Gemini.
3. Replace fixture matching with sourced brand and ingredient records plus RxNorm candidates. Keep unresolved matches explicit. Add evidence identifiers, version and jurisdiction for every interaction. No record means unknown.
4. Connect the existing Gemini client for independent image comparison. Generate explanations only from confirmed records with citations and clinician review. Build real authorization and privacy controls before considering any patient-facing deployment.
