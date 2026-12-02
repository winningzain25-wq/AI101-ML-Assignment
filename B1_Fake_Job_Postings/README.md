# B1 — Fraudulent Job Postings

**Notebook:** `notebook/B1_Fraudulent_Job_Postings.ipynb` (Google Colab ready)  ·  **Hardware:** CPU (≈10–15 min full run)
**Data:** kaggle shivamb/real-or-fake-fake-jobposting-prediction → fake_job_postings.csv

## What it does
Stratified 70/15/15 split; threshold = max fraud-F1 on validation; 4 models (incl. un-weighted LogReg) × 3 feature sets; bootstrap CIs.

## Run in Colab
1. Upload the notebook to Colab (File → Upload notebook) or open it from GitHub. CPU runtime is enough.
2. *(Optional)* set `USE_DRIVE = True` in the setup cell to keep data and results on Google Drive.
3. Runtime → Run all. Dataset needs Kaggle credentials **or** a manual upload — the first data cell prints exact instructions if the files are not found. No credentials are stored in the notebook.
4. Quick pipeline check first: set `SMOKE_TEST = True` (tiny subset; writes to `…/smoke/` folders, never to `full/`).

## Outputs (written under the notebook's BASE folder, `…/B1_Fraudulent_Job_Postings/`)
`figures/full/*.png`, `results/full/*.csv|json|tex` (+ `report_vars.tex`, LaTeX tables),  and a results zip in Colab (`/content/B1_outputs.zip`). **Copy `figures/full/` and `results/full/` into this folder, then build the report.**

## Report
`reports/B1_report_template.tex` — IEEE-style (uses `IEEEtran` if installed/Overleaf; falls back to a two-column article class). Numbers/tables are pulled automatically from `results/full/`; every red **[WRITE: …]** marker is analysis text you must write from your executed results (the notebook prints data-driven sentences to help). Fill in the AI-usage disclosure honestly. Compile (from `reports/`): `pdflatex B1_report_template.tex` ×2.

## Assumptions / things to confirm against the assignment PDF
- Split ratio (70/15/15) was not in the supplied assignment text — edit `VAL_FRAC`/`TEST_FRAC` if the PDF says otherwise.

## Execution status
See `../README.md` (honest status table). **No result files are included** — they appear only after you run the notebook.
