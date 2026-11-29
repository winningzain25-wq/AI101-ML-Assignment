# AI Use Disclosure

AI tools were used for assistance during this assignment.

## Scope of AI Assistance

The assistance included:
- Understanding machine learning concepts, evaluation metrics, and data-leakage prevention strategies.
- Assistance with coding, pipeline structuring, hyperparameter grid construction, and debugging.
- Notebook organization, figure formatting, and academic documentation/report drafting.
- Assistance with interpreting model evaluation results and repository setup.

## Task-Specific Notes

- **A1 — Breast Cancer Diagnosis (`A1_Breast_Cancer/`):** An AI coding assistant (Antigravity / Gemini) assisted in authoring the notebook structure, visualization scripts, dataset documentation, and IEEE-style report layout. All code was executed end-to-end in the local Python 3.11 `.venv` environment (`A1_Breast_Cancer_Diagnosis.ipynb`), and all reported metrics, confusion matrices, figures, and conclusions were verified directly from real experimental outputs.
- **A2 — Concrete Compressive Strength Prediction (`A2_Concrete_Strength/`):** An AI coding assistant (Antigravity / Gemini) assisted in authoring the notebook workflow, stateless domain feature engineering pipeline, visualization scripts, dataset documentation (`data/README.md`), and two-page IEEE-style report (`report/A2_Concrete_Strength_Report.html` and `.pdf`). All code was executed end-to-end in the local Python 3.11 `.venv` environment (`Concrete_Compressive_Strength_Prediction.ipynb`), and all cross-validation scores, held-out test metrics, residual diagnostics, feature importances, figures, and conclusions were verified directly from real experimental outputs.
- **A3 — Dry Bean Classification (`A3_Dry_Bean/`):** An AI coding assistant (Antigravity / Gemini) assisted in authoring the notebook workflow, duplicate and skewness audit, leakage-free `Pipeline` comparisons (`PowerTransformer`, `StandardScaler`, and six multiclass classifiers), visualization scripts, dataset documentation (`data/README.md`), and two-page IEEE-style report (`A3_Dry_Bean_Classification_Report.html` and `.pdf`). All code was executed end-to-end in the local Python 3.11 `.venv` environment (`Dry_Bean_Classification.ipynb`), and all 5-fold stratified CV scores, held-out test metrics, One-vs-Rest ROC-AUC curves, confusion matrices, permutation importances, and conclusions were verified directly from real experimental outputs.
- **B3 — Clothing Review Rating Prediction (`B3_Clothing_Reviews/`):** An AI coding assistant (Antigravity / Gemini) assisted in authoring the notebook workflow, text normalization and negation-preservation ablations, sparse TF-IDF `Pipeline` models, visualization scripts, dataset documentation (`data/README.md`), and two-page IEEE-style report (`B3_Clothing_Review_Report.html` and `.pdf`). All code was executed end-to-end in the local Python 3.11 `.venv` environment (`Clothing_Review_Rating_Prediction.ipynb`), and all 5-fold stratified CV scores, held-out test metrics, confusion matrices, n-gram weights, and conclusions were verified directly from real experimental outputs.
- **C2 — XSum News Summarisation (`C2_News_Summarisation/`):** An AI coding assistant (Antigravity / Gemini) assisted in authoring the notebook workflow, strided `EdinburghNLP/xsum` subset acquisition, extractive baselines (`Lead-1` and `TF-IDF Salient-Sentence`), `google/flan-t5-small` CPU inference pipeline, Colab-ready GPU fine-tuning guard block, ROUGE evaluation scripts, visualization plots, dataset documentation (`data/README.md`), and two-page IEEE-style report (`C2_XSum_Summarisation_Report.html` and `.pdf`). All non-GPU sections—including EDA, extractive baselines, pretrained `flan-t5-small` inference on 250 test articles, and ROUGE-1/2/L/Lsum scoring—were executed end-to-end on CPU in the local Python 3.11 `.venv` environment (`XSum_News_Summarisation.ipynb`); GPU fine-tuning was honestly skipped locally due to CPU-only hardware constraints.

## Verification Policy

All code, model results, metrics, plots, and conclusions are verified through actual execution and review. AI-generated outputs are not treated as experimental results unless they have been independently verified.
