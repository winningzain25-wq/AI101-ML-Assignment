# Dataset and Reproducibility Documentation — A3 Dry Bean Classification

## 1. Dataset Source and Citation

- **Name:** Dry Bean Dataset
- **Primary Source:** UCI Machine Learning Repository (Dataset ID: `602`)
- **UCI Repository URL:** <https://archive.ics.uci.edu/dataset/602/dry+bean+dataset>
- **Direct CSV URL:** <https://archive.ics.uci.edu/static/public/602/data.csv>
- **Original Authors:** Murat Koklu and Ilker Ali Ozkan (Selcuk University, 2020)
- **Foundational Citation:** M. Koklu and I. A. Ozkan, *"Multiclass classification of dry beans using computer vision and machine learning techniques,"* *Computers and Electronics in Agriculture*, vol. 174, p. 105507, 2020. DOI: `10.1016/j.compag.2020.105507`

---

## 2. Download Instructions

The notebook `A3_Dry_Bean/Dry_Bean_Classification.ipynb` automatically fetches the dataset programmatically via `ucimlrepo` and caches a local gitignored CSV copy at `A3_Dry_Bean/data/dry_bean_uci.csv` (with automatic offline fallback to the cached CSV).

### Option A — Programmatic Fetch via `ucimlrepo` (Default in Notebook)

```python
from ucimlrepo import fetch_ucirepo

dry_bean = fetch_ucirepo(id=602)
df_raw = dry_bean.data.original   # (13611, 17)
```

### Option B — Direct Download from UCI

Download the archive directly from:
<https://archive.ics.uci.edu/dataset/602/dry+bean+dataset>

> **Repository Policy:** Raw/cached CSV datasets (`*.csv`) are excluded by `.gitignore` and are not committed to GitHub.

---

## 3. Dataset Characteristics

- **Raw Instances:** 13,611 dry bean seed specimens.
- **Deduplicated Instances:** 13,543 unique records after removing **68 exact duplicate rows** (all 68 belong to the `HOROZ` class).
- **Data Quality Verified:**
  - Missing values: **0**
  - Infinite values: **0**
  - Negative feature values: **0**
  - Exact duplicates: **68** (all `HOROZ`; removed prior to splitting)
- **Target (`Class`) — 7 Registered Varieties (Deduplicated `n = 13,543`):**
  1. `DERMASON`: 3,546 (26.18%)
  2. `SIRA`: 2,636 (19.46%)
  3. `SEKER`: 2,027 (14.97%)
  4. `HOROZ`: 1,860 (13.73%) — reduced from 1,928 after removing 68 exact duplicates
  5. `CALI`: 1,630 (12.04%)
  6. `BARBUNYA`: 1,322 (9.76%)
  7. `BOMBAY`: 522 (3.85%)
  - Majority-to-minority imbalance ratio: **6.79 : 1** (`DERMASON` vs. `BOMBAY`).
- **Input Features (16):**
  - 12 dimensional/geometric descriptors: `Area` (`int64`), `Perimeter` (`float64`), `MajorAxisLength`, `MinorAxisLength`, `AspectRatio`, `Eccentricity`, `ConvexArea` (`int64`), `EquivDiameter`, `Extent`, `Solidity`, `Roundness`, `Compactness`.
  - 4 derived shape factors: `ShapeFactor1`, `ShapeFactor2`, `ShapeFactor3`, `ShapeFactor4`.

---

## 4. Preprocessing and Duplicate Handling

1. **Exact Duplicate Removal:** All 68 exact duplicate rows (`df_raw.duplicated()`) are removed prior to splitting so identical feature vectors cannot straddle training and test partitions. Biological size extremes (such as `BOMBAY`) are intentionally preserved.
2. **Stratified Train–Test Split:** Reproducible 80% / 20% stratified split (`RANDOM_STATE = 42`), creating **10,834 training samples** and **2,709 held-out test samples** preserving exact class proportions.
3. **Leakage-Free Pipelines:**
   - Scale-sensitive models (`LogisticRegression`, `KNeighborsClassifier`, `SVC`) encapsulate `StandardScaler` (and `PowerTransformer(method="yeo-johnson")` where selected via CV) inside `sklearn.pipeline.Pipeline`, fitting scaling/power parameters exclusively on training folds during 5-fold `StratifiedKFold` CV.
   - Tree ensembles (`RandomForestClassifier`, `HistGradientBoostingClassifier`) operate directly on unscaled features.
   - Exploratory PCA is fit strictly on standardized `X_train` observations.

---

## 5. Reproduction Instructions

From the workspace root `D:\AI101-ML-Assignment`:

1. **Activate the Python 3.11 virtual environment:**
   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```
2. **Execute the notebook end-to-end:**
   ```powershell
   cd A3_Dry_Bean
   jupyter nbconvert --to notebook --execute --ExecutePreprocessor.timeout=900 --inplace Dry_Bean_Classification.ipynb
   ```
3. **Expected Outputs:**
   - All cells execute cleanly with deterministic results (`RANDOM_STATE = 42`, `N_JOBS = 1`).
   - Ten 300 DPI PNG figures are generated in `A3_Dry_Bean/figures/`.
   - Local gitignored dataset cache is saved at `A3_Dry_Bean/data/dry_bean_uci.csv`.
