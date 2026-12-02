# C3 — Flickr8k Image Captioning

**Notebook:** `notebook/C3_Flickr8k_Image_Captioning.ipynb` (Google Colab ready)  ·  **Hardware:** GPU (T4, ≈20–40 min full run)
**Data:** kaggle adityajn105/flickr8k → Images/ + captions.txt

## What it does
Image-level 6000/1000/1091 split; frozen ResNet-50 7×7 grid cached; baseline LSTM vs soft-attention LSTM trained from scratch; greedy + beam 3/5; corpus BLEU-1..4, 5 references.

## Run in Colab
1. Upload the notebook to Colab (File → Upload notebook) or open it from GitHub. Runtime → Change runtime type → GPU.
2. *(Optional)* set `USE_DRIVE = True` in the setup cell to keep data, checkpoints and results on Google Drive.
3. Runtime → Run all. Dataset needs Kaggle credentials **or** a manual upload — the first data cell prints exact instructions if the files are not found. No credentials are stored in the notebook.
4. Quick pipeline check first: set `SMOKE_TEST = True` (tiny subset; writes to `…/smoke/` folders, never to `full/`).

## Outputs (written under the notebook's BASE folder, `…/C3_Flickr8k_Image_Captioning/`)
`figures/full/*.png`, `results/full/*.csv|json|tex` (+ `report_vars.tex`, LaTeX tables), `checkpoints/full/*.pt` (not for Git), and a results zip in Colab (`/content/C3_outputs.zip`). **Copy `figures/full/` and `results/full/` into this folder, then build the report.**

## Report
`reports/C3_report_template.tex` — IEEE-style (uses `IEEEtran` if installed/Overleaf; falls back to a two-column article class). Numbers/tables are pulled automatically from `results/full/`; every red **[WRITE: …]** marker is analysis text you must write from your executed results (the notebook prints data-driven sentences to help). Fill in the AI-usage disclosure honestly. Compile (from `reports/`): `pdflatex C3_report_template.tex` ×2.

## Assumptions / things to confirm against the assignment PDF
- Split sizes and beam widths come from the supplied task description, not the PDF. METEOR/CIDEr not computed.

## Execution status
See `../README.md` (honest status table). **No result files are included** — they appear only after you run the notebook.
