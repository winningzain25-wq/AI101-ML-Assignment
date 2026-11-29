# Dataset and Reproducibility Documentation — B3 Clothing Review Rating Prediction

## 1. Dataset Source

- **Name:** Women's E-Commerce Clothing Reviews
- **Primary Public CSV Mirror Used:** <https://raw.githubusercontent.com/AFAgarap/ecommerce-reviews-analysis/master/Womens%20Clothing%20E-Commerce%20Reviews.csv>
- **Original Provenance:** Real anonymized women's apparel e-commerce customer review dataset (23,486 rows, 10 attributes + CSV index column).
- **Target Variable:** `Rating` (integer score `1` through `5`).
- **Predictor Used:** `Review Text` exclusively (metadata and target-coupled columns such as `Recommended IND` and `Positive Feedback Count` are excluded to prevent target leakage).

---

## 2. Dataset Download Instructions

The notebook `B3_Clothing_Reviews/Clothing_Review_Rating_Prediction.ipynb` checks for a local gitignored cache at `B3_Clothing_Reviews/data/womens_clothing_reviews.csv` and automatically downloads the CSV from the GitHub raw URL above if absent.

```python
import io, requests, pandas as pd

url = (
    "https://raw.githubusercontent.com/AFAgarap/ecommerce-reviews-analysis/"
    "master/Womens%20Clothing%20E-Commerce%20Reviews.csv"
)
df_raw = pd.read_csv(io.BytesIO(requests.get(url, timeout=30).content))
```

> **Repository Policy:** Raw/cached CSV datasets (`*.csv`) are excluded by `.gitignore` and are never committed to GitHub.

---

## 3. Dataset Description & Audit Findings

- **Raw Shape:** `23,486` rows × `11` columns (`Unnamed: 0`, `Clothing ID`, `Age`, `Title`, `Review Text`, `Rating`, `Recommended IND`, `Positive Feedback Count`, `Division Name`, `Department Name`, `Class Name`).
- **Missing Values:**
  - `Review Text`: **845** missing (`3.60%`) — removed because rating prediction relies solely on review text.
  - `Title`: 3,810 missing; `Division Name`, `Department Name`, `Class Name`: 14 missing each (unused in modeling).
- **Duplicate Review Texts:** **7** duplicate non-empty `Review Text` records removed prior to splitting to prevent train–test leakage.
- **Final Cleaned Sample Count:** **`22,634`** unique non-empty reviews.
- **Rating Distribution (`n = 22,634`):**
  - Rating `1`: `821` (`3.63%`)
  - Rating `2`: `1,548` (`6.84%`)
  - Rating `3`: `2,823` (`12.47%`)
  - Rating `4`: `4,908` (`21.68%`)
  - Rating `5`: `12,534` (`55.38%`)
  - Majority-to-minority class imbalance ratio: **15.27 : 1** (`Rating 5` vs. `Rating 1`).

---

## 4. Data Cleaning & Text Preprocessing

1. **Missing & Duplicate Text Removal:** Dropped 845 rows missing `Review Text` and 7 duplicate review strings before partitioning (`23,486 -> 22,634`).
2. **Stratified 80/20 Split:** Fixed `RANDOM_STATE = 42` producing **18,107 training** and **4,527 held-out test** reviews preserving exact rating proportions.
3. **Text Normalization:** Lowercasing, preserving apostrophes (`don't`, `didn't`), removing punctuation noise, and collapsing whitespace—while **retaining negation tokens** (`stop_words=None`), verified via 5-fold CV to outperform English stop-word stripping.
4. **Leakage-Free Sparse TF-IDF:** `TfidfVectorizer(ngram_range=(1, 2), sublinear_tf=True, min_df=2)` fit strictly inside `sklearn.pipeline.Pipeline` training folds alongside `class_weight="balanced"` for linear classifiers.

---

## 5. Reproducibility Instructions

From `D:\AI101-ML-Assignment`:

1. **Activate `.venv`:**
   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```
2. **Execute the notebook end-to-end:**
   ```powershell
   cd B3_Clothing_Reviews
   jupyter nbconvert --to notebook --execute --ExecutePreprocessor.timeout=900 --inplace Clothing_Review_Rating_Prediction.ipynb
   ```
3. **Expected Outputs:** All cells execute cleanly (`RANDOM_STATE = 42`, `N_JOBS = 1`), saving nine 300 DPI PNG figures in `B3_Clothing_Reviews/figures/` and caching the gitignored CSV in `B3_Clothing_Reviews/data/womens_clothing_reviews.csv`.
