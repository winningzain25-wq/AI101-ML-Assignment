# Dataset and Reproducibility Documentation — A1 Breast Cancer Diagnosis

## 1. Dataset Source

- **Name:** Breast Cancer Wisconsin (Diagnostic) Data Set (WDBC)
- **Primary Source:** UCI Machine Learning Repository (Dataset ID: `17`)
- **UCI Repository URL:** <https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic>
- **Dataset DOI:** `10.24432/C5DW2B`
- **Original Creators:** William H. Wolberg, W. Nick Street, and Olvi L. Mangasarian (University of Wisconsin, 1993)
- **Foundational Reference:** W. N. Street, W. H. Wolberg, and O. L. Mangasarian, *"Nuclear feature extraction for breast tumor diagnosis,"* *Electronic Imaging*, vol. 1905, pp. 861–870, 1993. DOI: `10.1117/12.148698`
- **Equivalent Cross-Check Reference:** `scikit-learn` (`sklearn.datasets.load_breast_cancer`) provides an identical copy of the 569 × 30 feature matrix and binary diagnostic targets (verified numerically to `0.0` maximum absolute feature difference).

---

## 2. Download Instructions

The notebook automatically fetches the dataset programmatically via `ucimlrepo` (with an automatic fallback to `scikit-learn` if offline) and caches a local gitignored CSV copy at `A1_Breast_Cancer/data/wdbc_uci.csv`.

### Option A — Programmatic Fetch via `ucimlrepo` (Default in Notebook)

```python
from ucimlrepo import fetch_ucirepo

wdbc = fetch_ucirepo(id=17)
X = wdbc.data.features   # (569, 30)
y = wdbc.data.targets    # (569, 1) -> 'B' (Benign), 'M' (Malignant)
```

### Option B — Direct Download from UCI

Download `wdbc.data` and `wdbc.names` directly from:
<https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic>

### Option C — `scikit-learn` Built-in Loader (Offline Fallback)

```python
from sklearn.datasets import load_breast_cancer

bundle = load_breast_cancer(as_frame=True)
# Note: in sklearn, target 0 = malignant, 1 = benign.
# Our pipeline maps Malignant -> 1 (positive class) and Benign -> 0 (negative class).
```

> **Repository Policy:** Raw/cached CSV datasets (`*.csv`) are excluded via `.gitignore` and are not committed to Git. No files exceeding 50 MB are tracked.

---

## 3. Dataset Description

- **Instances:** 569 fine-needle aspirate (FNA) breast mass specimens.
- **Target Classes:**
  - **Benign (`B`, encoded as `0`):** 357 samples (62.74%)
  - **Malignant (`M`, encoded as `1`, positive class):** 212 samples (37.26%)
- **Predictive Features:** 30 continuous real-valued morphological descriptors computed from digitized FNA cell nucleus images. Ten core geometric/textural attributes are measured across three summary statistics (`mean`, `se` = standard error, `worst` = mean of three largest values):
  1. `radius` (mean distance from center to perimeter points)
  2. `texture` (standard deviation of gray-scale values)
  3. `perimeter`
  4. `area`
  5. `smoothness` (local variation in radius lengths)
  6. `compactness` ($\text{perimeter}^2 / \text{area} - 1.0$)
  7. `concavity` (severity of concave portions of the contour)
  8. `concave_points` (number of concave portions of the contour)
  9. `symmetry`
  10. `fractal_dimension` ("coastline approximation" − 1)
- **Data Quality Verified:**
  - Missing values: **0**
  - Infinite values: **0**
  - Duplicate feature rows: **0**
  - Duplicate IDs: **0** (the `ID` column is dropped prior to modeling)

---

## 4. Preprocessing Applied

1. **Identifier Removal:** The `ID` column is excluded from all modeling features.
2. **Target Standardization:** Categorical labels are mapped consistently to `Malignant = 1` (positive class for Recall/Sensitivity and ROC-AUC evaluation) and `Benign = 0` (negative class).
3. **Train-Test Split:** Stratified 80% / 20% split (`random_state=42`), producing 455 training samples (285 Benign, 170 Malignant) and 114 test samples (72 Benign, 42 Malignant).
4. **Leakage-Free Scaling:** `StandardScaler` (zero mean, unit variance) is encapsulated inside each scale-sensitive model's `sklearn.pipeline.Pipeline` (`LogisticRegression`, `SVC`, `KNeighborsClassifier`), ensuring scaling statistics are computed strictly within training folds during 5-fold stratified cross-validation and final training. Tree ensembles (`RandomForestClassifier`, `GradientBoostingClassifier`) operate directly on unscaled continuous features.

---

## 5. Reproducibility Instructions

From the workspace root `D:\AI101-ML-Assignment`:

1. **Activate the Python 3.11 virtual environment:**
   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```
2. **Verify dependencies** (pre-installed in `.venv`, listed in `requirements.txt`):
   - `numpy`, `pandas`, `scipy`, `scikit-learn`, `matplotlib`, `seaborn`, `jupyter`, `ipykernel`, `ucimlrepo`, `joblib`
3. **Execute the notebook end-to-end:**
   ```powershell
   cd A1_Breast_Cancer
   jupyter nbconvert --to notebook --execute --inplace A1_Breast_Cancer_Diagnosis.ipynb
   ```
4. **Expected Outputs:**
   - All cells in `A1_Breast_Cancer/A1_Breast_Cancer_Diagnosis.ipynb` execute cleanly with deterministic results (`RANDOM_STATE = 42`).
   - Eight high-resolution PNG figures (300 DPI) are generated in `A1_Breast_Cancer/figures/`.
   - Local gitignored dataset cache is written to `A1_Breast_Cancer/data/wdbc_uci.csv`.
