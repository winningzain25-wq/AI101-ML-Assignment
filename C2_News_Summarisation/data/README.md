# Dataset and Reproducibility Documentation — C2 XSum News Summarisation

## 1. Dataset Source

- **Dataset Name:** XSum (Extreme Summarization)
- **Hugging Face Dataset ID:** `EdinburghNLP/xsum` (<https://huggingface.co/datasets/EdinburghNLP/xsum>)
- **Original Provenance:** BBC News articles paired with professionally authored single-sentence abstractive standfirst summaries.
- **Citation:** S. Narayan, S. B. Cohen, and M. Lapata, *"Don't Give Me the Details, Just the Summary! Topic-Aware Convolutional Neural Networks for Extreme Summarization,"* in *Proc. EMNLP*, 2018, pp. 1797–1807.
- **Fields:** `document` (article text), `summary` (reference one-sentence summary), `id` (BBC article identifier).

---

## 2. Dataset Download & Sample Selection

To respect 8 GB RAM and avoid committing multi-hundred-megabyte datasets to GitHub, deterministic strided subsets are retrieved via the Hugging Face Datasets Server API (`datasets-server.huggingface.co/rows`) and cached locally as gitignored CSVs in `C2_News_Summarisation/data/`:

- **Training Subset:** `1,500` examples (`stride = 12,000` across `204,045` full training rows) → `xsum_train.csv`
- **Validation Subset:** `250` examples (`stride = 4,000` across `11,332` full validation rows) → `xsum_val.csv`
- **Test Subset:** `250` examples (`stride = 4,000` across `11,334` full test rows) → `xsum_test.csv`

> **Repository Policy:** CSV files (`*.csv`) are excluded by `.gitignore` and never committed to Git. Model weights are cached inside `.venv/hf_cache` (also gitignored via `.venv/`).

---

## 3. Preprocessing

1. **Whitespace Normalization:** Consecutive whitespace/newlines are collapsed while retaining sentence punctuation and case for SentencePiece tokenization and sentence splitting.
2. **Integrity Audit:** Confirmed `0` missing or empty `document`/`summary` values and `0` cross-split `id` overlaps.
3. **Tokenization & Truncation:** Inputs for `google/flan-t5-small` are prefixed with `"Summarize the following news article in one sentence:\n\n"` and truncated at `512` encoder tokens (`max_new_tokens = 48`, `num_beams = 2`, `no_repeat_ngram_size = 3`).

---

## 4. Model & Hardware Requirements (Local CPU vs. Google Colab GPU)

- **Local CPU Execution (8 GB RAM):**
  - Extractive baselines (`Lead-1`, `TF-IDF Salient-Sentence`) and pretrained `google/flan-t5-small` (~77M params) inference across all `250` held-out test articles execute deterministically on CPU (`DEVICE = "cpu"`).
  - **Fine-Tuning Limitation:** Backpropagation across 1,500 512-token sequences is impractical on CPU with 8 GB RAM; Section 20 honestly skips local fine-tuning when `torch.cuda.is_available()` is `False` and never fabricates fine-tuned metrics.
- **Google Colab GPU Instructions (Optional Fine-Tuning):**
  1. Open `C2_News_Summarisation/XSum_News_Summarisation.ipynb` in Google Colab and select `Runtime -> Change runtime type -> T4 GPU`.
  2. Install dependencies (`pip install transformers sentencepiece rouge-score datasets`).
  3. Run all cells (`HAS_GPU = True` enables Section 20 mixed-precision `fp16` fine-tuning with `batch_size=8`, `grad_accum=2`, `lr=3e-4`, `epochs=3`).

---

## 5. Local Reproduction Instructions

From `D:\AI101-ML-Assignment`:

1. **Activate `.venv`:**
   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```
2. **Execute the notebook end-to-end:**
   ```powershell
   cd C2_News_Summarisation
   jupyter nbconvert --to notebook --execute --ExecutePreprocessor.timeout=1200 --inplace XSum_News_Summarisation.ipynb
   ```
3. **Expected Outputs:** Generates seven 300 DPI PNG figures in `C2_News_Summarisation/figures/` and computes actual ROUGE-1, ROUGE-2, ROUGE-L, and ROUGE-Lsum scores over all `250` held-out test articles.
