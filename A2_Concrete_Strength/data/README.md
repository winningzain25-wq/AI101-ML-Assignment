# Dataset and Reproducibility Documentation — A2 Concrete Compressive Strength Prediction

## 1. Dataset Source

- **Name:** Concrete Compressive Strength
- **Primary Source:** UCI Machine Learning Repository (Dataset ID: `165`)
- **UCI Repository URL:** <https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength>
- **Direct Data CSV URL:** <https://archive.ics.uci.edu/static/public/165/data.csv>
- **Original Creator:** Prof. I-Cheng Yeh (Department of Information Management, Chung-Hua University, Taiwan, 1998)
- **Foundational Reference:** I-Cheng Yeh, *"Modeling of strength of high-performance concrete using artificial neural networks,"* *Cement and Concrete Research*, vol. 28, no. 12, pp. 1797–1808, 1998. DOI: `10.1016/S0008-8846(98)00165-3`

---

## 2. Download Instructions

The notebook `A2_Concrete_Strength/Concrete_Compressive_Strength_Prediction.ipynb` automatically fetches the dataset programmatically via `ucimlrepo` and caches a local gitignored CSV copy at `A2_Concrete_Strength/data/concrete_uci.csv` (with automatic fallback to the cached CSV if offline).

### Option A — Programmatic Fetch via `ucimlrepo` (Default in Notebook)

```python
from ucimlrepo import fetch_ucirepo

concrete = fetch_ucirepo(id=165)
df_raw = concrete.data.original   # (1030, 9)
```

### Option B — Direct Download from UCI

Download `Concrete_Data.xls` or the dataset archive directly from:
<https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength>

> **Repository Policy:** Raw/cached CSV datasets (`*.csv`) are excluded via `.gitignore` and are not committed to Git. No files exceeding 50 MB are tracked.

---

## 3. Dataset Description

- **Raw Instances:** 1,030 concrete specimen test records.
- **Deduplicated Instances:** 1,005 unique records after removing **25 exact duplicate rows** (identical across all 9 columns).
- **Data Quality Verified:**
  - Missing values: **0**
  - Infinite values: **0**
  - Exact duplicate rows (all 9 columns): **25** (removed prior to splitting to prevent train–test leakage)
  - Remaining feature-only duplicates (identical 8 inputs, differing measured strength): **22 rows across 9 unique formulations** (retained as authentic experimental variance)

### Target Variable

| Variable | Role | Type | Unit | Range (n = 1,005) | Mean ± Std |
|---|---|---|---|---|---|
| `Concrete compressive strength` | Target | Continuous (`float64`) | MPa (Megapascals) | 2.33 – 82.60 | 35.25 ± 16.28 |

### Input Features (8)

| # | Feature Name | Unit | Dtype | Min – Max (n = 1,005) | Notes |
|---|---|---|---|---|---|
| 1 | `Cement` | kg/m³ | `float64` | 102.0 – 540.0 | Strictly positive (0 zeros) |
| 2 | `Blast Furnace Slag` | kg/m³ | `float64` | 0.0 – 359.4 | Supplementary cementitious material (470 zeros / 46.8%) |
| 3 | `Fly Ash` | kg/m³ | `float64` | 0.0 – 200.1 | Pozzolanic mineral admixture (541 zeros / 53.8%) |
| 4 | `Water` | kg/m³ | `float64` | 121.8 – 247.0 | Strictly positive (0 zeros) |
| 5 | `Superplasticizer` | kg/m³ | `float64` | 0.0 – 32.2 | Water-reducing admixture (378 zeros / 37.6%) |
| 6 | `Coarse Aggregate` | kg/m³ | `float64` | 801.0 – 1145.0 | Strictly positive (0 zeros) |
| 7 | `Fine Aggregate` | kg/m³ | `float64` | 594.0 – 992.6 | Strictly positive (0 zeros) |
| 8 | `Age` | day | `int64` | 1 – 365 | 14 discrete curing intervals; 419 samples (41.7%) at 28 days |

---

## 4. Preprocessing & Feature Engineering

1. **Exact Duplicate Removal:** The 25 exact duplicate records (`df_raw.duplicated()`) are removed prior to splitting, yielding 1,005 rows.
2. **Train–Test Split:** Reproducible 80% / 20% split (`random_state=42`), producing **804 training samples** and **201 held-out test samples**.
3. **Stateless Domain Feature Engineering (`FunctionTransformer` inside `Pipeline`):** Six leakage-free features derived strictly per sample without target or dataset statistics:
   - `Water_Cement_Ratio = Water / Cement` (Abrams' law)
   - `Cement_Water_Ratio = Cement / Water` (linearized binder-water term)
   - `Log_Age = ln(1 + Age)` (logarithmic hydration kinetics)
   - `Total_Binder = Cement + Blast Furnace Slag + Fly Ash` (total cementitious mass)
   - `Water_Binder_Ratio = Water / Total_Binder` (effective w/b ratio)
   - `Coarse_Fine_Ratio = Coarse Aggregate / Fine Aggregate` (aggregate packing ratio)
4. **Leakage-Free Scaling & Polynomial Expansion:** `PolynomialFeatures` and `StandardScaler` are encapsulated inside each scale-sensitive `sklearn.pipeline.Pipeline` (`LinearRegression`, `Ridge`, `MLPRegressor`), ensuring all scaling statistics are fit exclusively inside training folds during 5-fold cross-validation (`KFold(n_splits=5, shuffle=True, random_state=42)`) and final model fitting.

---

## 5. Reproducibility Instructions

From the workspace root `D:\AI101-ML-Assignment`:

1. **Activate the Python 3.11 virtual environment:**
   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```
2. **Verify dependencies** (pre-installed in `.venv`, listed in root `requirements.txt`):
   - `numpy`, `pandas`, `scipy`, `scikit-learn`, `matplotlib`, `seaborn`, `jupyter`, `ipykernel`, `nbconvert`, `ucimlrepo`, `joblib`
3. **Execute the notebook end-to-end:**
   ```powershell
   cd A2_Concrete_Strength
   jupyter nbconvert --to notebook --execute --ExecutePreprocessor.timeout=600 --inplace Concrete_Compressive_Strength_Prediction.ipynb
   ```
4. **Expected Outputs:**
   - All cells execute cleanly with deterministic results (`RANDOM_STATE = 42`, `N_JOBS = 1`).
   - Nine high-resolution PNG figures (300 DPI) are generated in `A2_Concrete_Strength/figures/`.
   - Local gitignored dataset cache is written to `A2_Concrete_Strength/data/concrete_uci.csv`.
