# B2 — Wine Review Prediction

**Notebook:** `notebook/B2_Wine_Review_Prediction.ipynb` (Google Colab ready)  ·  **Hardware:** CPU (≈15–25 min full run)
**Data:** kaggle zynicide/wine-reviews → winemag-data-130k-v2.csv

## What it does
Exact-duplicate removal before a random 80/10/10 split; Mean baseline, Ridge, SGD, HistGradientBoosting × metadata/text/combined; duplicate-leakage experiment; residual + band analysis.

## Run in Colab
1. Upload the notebook to Colab (File → Upload notebook) or open it from GitHub. CPU runtime is enough.
2. *(Optional)* set `USE_DRIVE = True` in the setup cell to keep data and results on Google Drive.
3. Runtime → Run all. Dataset needs Kaggle credentials **or** a manual upload — the first data cell prints exact instructions if the files are not found. No credentials are stored in the notebook.
4. Quick pipeline check first: set `SMOKE_TEST = True` (tiny subset; writes to `…/smoke/` folders, never to `full/`).

## Outputs (written under the notebook's BASE folder, `…/B2_Wine_Review_Prediction/`)
`figures/full/*.png`, `results/full/*.csv|json|tex` (+ `report_vars.tex`, LaTeX tables),  and a results zip in Colab (`/content/B2_outputs.zip`). **Copy `figures/full/` and `results/full/` into this folder, then build the report.**

## Report
`reports/B2_report_template.tex` — IEEE-style (uses `IEEEtran` if installed/Overleaf; falls back to a two-column article class). Numbers/tables are pulled automatically from `results/full/`; every red **[WRITE: …]** marker is analysis text you must write from your executed results (the notebook prints data-driven sentences to help). Fill in the AI-usage disclosure honestly. Compile (from `reports/`): `pdflatex B2_report_template.tex` ×2.

## Assumptions / things to confirm against the assignment PDF
- Split ratio (80/10/10) was not in the supplied assignment text — edit `VAL_FRAC`/`TEST_FRAC` if the PDF says otherwise.

## Execution status
See `../README.md` (honest status table). **No result files are included** — they appear only after you run the notebook.
