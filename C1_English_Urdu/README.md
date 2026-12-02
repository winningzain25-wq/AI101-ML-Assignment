# C1 — English Urdu Translation

**Notebook:** `notebook/C1_English_Urdu_Translation.ipynb` (Google Colab ready)  ·  **Hardware:** GPU (T4, ≈30–45 min full run)
**Data:** Hugging Face Helsinki-NLP/opus-100 (en-ur) — downloaded automatically, no login

## What it does
Cleaned ≤100k pairs; SentencePiece BPE 8k; BiGRU + Bahdanau attention + GRU decoder trained from scratch; greedy + beam-4; BLEU + chrF vs pretrained opus-mt-en-ur on one shared test subset.

## Run in Colab
1. Upload the notebook to Colab (File → Upload notebook) or open it from GitHub. Runtime → Change runtime type → GPU.
2. *(Optional)* set `USE_DRIVE = True` in the setup cell to keep data, checkpoints and results on Google Drive.
3. Runtime → Run all. The dataset downloads from Hugging Face automatically.
4. Quick pipeline check first: set `SMOKE_TEST = True` (tiny subset; writes to `…/smoke/` folders, never to `full/`).

## Outputs (written under the notebook's BASE folder, `…/C1_English_Urdu_Translation/`)
`figures/full/*.png`, `results/full/*.csv|json|tex` (+ `report_vars.tex`, LaTeX tables), `checkpoints/full/*.pt` (not for Git), and a results zip in Colab (`/content/C1_outputs.zip`). **Copy `figures/full/` and `results/full/` into this folder, then build the report.**

## Report
`reports/C1_report_template.tex` — IEEE-style (uses `IEEEtran` if installed/Overleaf; falls back to a two-column article class). Numbers/tables are pulled automatically from `results/full/`; every red **[WRITE: …]** marker is analysis text you must write from your executed results (the notebook prints data-driven sentences to help). Fill in the AI-usage disclosure honestly. Compile (from `reports/`): `pdflatex C1_report_template.tex` ×2.

## Assumptions / things to confirm against the assignment PDF
- 30-word limit, ratio 2.5, 8k vocab and beam 4 come from the supplied task description, not the PDF; pretrained model may have seen OPUS data.

## Execution status
See `../README.md` (honest status table). **No result files are included** — they appear only after you run the notebook.
