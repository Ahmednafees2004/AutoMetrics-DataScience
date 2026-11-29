# AutoMetrics

CSC 3780 — Fundamentals of Data Science group project.

**Research question: Why are some car brands more expensive than others?**

We explore how brand, body type, performance, listed safety features, and vehicle age relate to prices in an edited Kaggle automotive dataset. The current cleaned CSV contains 100,000 rows and 26 columns. These analyses describe associations, not causal explanations. Original price is the primary price measure; MSRP provides a secondary comparison.

## Project structure

```text
AutoMetrics-DataScience/
├── data/
│   ├── raw/cars_dataset.csv                   # Raw UTF-8 CSV; ignored by Git
│   ├── processed/cars_dataset_cleaned.csv     # Shared analysis input; ignored
│   └── Data_Cleaning_Script.py
├── notebooks/
│   ├── 01_dataset_exploration.ipynb
│   ├── 02_brand_price_comparison.ipynb
│   ├── 03_price_measure_comparison.ipynb
│   └── 04_brand_feature_comparison.ipynb
├── figures/                                 # Notebook 04 figure exports
├── report/                                  # Reserved for report source and final PDF
├── presentation/AutoMetrics_Presentation.pptx # Current 15-slide presentation
├── README.md
├── requirements.txt
└── .gitignore
```

Historical backups, validation copies, and older supporting exports are kept outside the repository. They are not required to run the notebooks. Empty local directories may not appear in a fresh clone; tracked `.gitkeep` files preserve the main output folders.

## Notebooks

| Notebook | Purpose |
| --- | --- |
| `01_dataset_exploration.ipynb` | Dataset preview, dimensions, types, missing values, duplicates, descriptive statistics, brand/body-type counts, and original-price relationships with vehicle characteristics. |
| `02_brand_price_comparison.ipynb` | Original-price comparisons by brand and within SUVs/sedans, performance/safety correlations, and median MSRP by brand. Includes Dachi's corrected missing-value explanations and statistics. |
| `03_price_measure_comparison.ipynb` | Price availability, paired original-price/MSRP differences, comparison of correlations, and MSRP plots by body type, performance, and vehicle age. |
| `04_brand_feature_comparison.ipynb` | Brand-group feature summaries, price comparisons within power-to-weight quartiles and SUVs, within-group correlations, and dataset-origin checks. Exports three figures. |

All four notebooks read the same cleaned CSV and contain saved outputs. Plots are generated from data rather than loaded from exported PNGs. The luxury grouping in Notebook 02 is manually defined (Mercedes-Benz, BMW, Audi, Lexus), not a dataset classification. The original MSRP visualization contribution is represented across Notebooks 02 and 03.

## Data and cleaning

Obtain the team's agreed raw CSV and place it at `data/raw/cars_dataset.csv`. Dataset files are not distributed through GitHub. A fresh clone therefore requires local data before execution.

`data/Data_Cleaning_Script.py`:

- Reads a genuine UTF-8 CSV using paths relative to the script, independent of the launch directory.
- Trims surrounding whitespace in text columns and treats blank text as missing.
- Removes exact duplicate rows after text normalization and retains all columns.
- Preserves missing prices, reliability scores, and model variants; it does not impute values.
- Reports missing, zero, and negative prices and repeated vehicle IDs without automatically removing unusual prices.
- Saves a separate cleaned CSV and prints before/after counts.

The raw CSV is never overwritten. **Running the cleaning script replaces the processed CSV**, so use it only when intentionally regenerating the agreed cleaned input. To review existing analysis, use the existing shared cleaned CSV without rerunning cleaning.

The current cleaned dataset has 1,000 missing original prices and 2,000 missing MSRP values. Original-price summaries use 99,000 available values; MSRP summaries use 98,000; paired-price comparisons use 97,022 complete pairs. Notebook-specific temporary selections do not modify the saved dataset. No predictive models are implemented; machine learning is optional for this project.

## Excel-to-CSV migration and preservation

The original `data/raw/cars_dataset_edited.csv.xlsx` and `data/processed/cars_dataset_cleaned.xlsx` remain unchanged as local reference files. Only CSV files are used by the cleaning script and all four active notebooks. CSV files and Excel files are ignored by Git.

If starting with the agreed raw Excel file rather than the team's CSV, convert its first worksheet once from the project root (do not rename the extension):

```python
from pathlib import Path
import pandas as pd

raw_csv = Path("data/raw/cars_dataset.csv")
if raw_csv.exists():
    raise FileExistsError("Raw CSV already exists; review it before replacing it.")
raw_data = pd.read_excel("data/raw/cars_dataset_edited.csv.xlsx")
raw_data.to_csv(raw_csv, index=False, encoding="utf-8")
```

The migration was checked against both original Excel files for dimensions, column order, data types, missing-value locations, and numerical/text equivalence in the project environment. The raw CSV and newly cleaned CSV exactly preserve the raw Excel values. Compared with the older cleaned Excel export, 22 power-to-weight and 28 torque-to-weight values differ by at most 5.69e-14 because of the earlier Excel serialization. Prices, missing values, correlations, and power-quartile membership are unchanged. No rounding was applied to hide these differences. Each file contains 100,000 rows and 26 columns. No prices were imputed and no raw dataset values changed. CSV does not carry Excel formatting or type metadata; teammates should use the agreed files and validate inferred types if changing library versions.

Notebook loaders use relative `Path` objects with forward-slash paths supported on macOS and Windows. Launch from the repository root or `notebooks/`; the cleaning script resolves its paths relative to its own location. Select the project virtual environment as the notebook kernel. The migration is verified on macOS; Windows has not been executed in this environment.

## Environment and dependencies

Python 3.12 was used for verification. From the project root:

```bash
python -m venv .venv
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

`requirements.txt` includes pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Jupyter, and openpyxl. Openpyxl is retained for the original Excel files and optional migration checks; routine CSV analysis does not require Excel support; scikit-learn is listed but is not used by the current EDA. Dependencies are currently unpinned.

## Run the analysis

With the virtual environment active and the shared cleaned CSV available:

```bash
jupyter notebook
```

Open the four notebooks under `notebooks/` in numerical order. Select the project's virtual environment as the kernel, restart the kernel, and run all cells. Each notebook loads its own data and can run independently. Paths support starting from either the project root or the notebooks directory. Preserve any unsaved editor changes separately before replacing or reloading notebook files.

Alternatively, from the project root:

```bash
python -m jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=180 notebooks/01_dataset_exploration.ipynb notebooks/02_brand_price_comparison.ipynb notebooks/03_price_measure_comparison.ipynb notebooks/04_brand_feature_comparison.ipynb
```

This command refreshes saved notebook outputs; it does not write datasets. The CSV validation runs all four notebooks in fresh kernels: 21, 8, 13, and 11 code cells respectively, with 6, 4, 7, and 3 saved figures (Notebook 04's first figure contains four panels). Notebook 04 also refreshes three PNG exports under `figures/`.

Notebook 04 currently emits two pandas deprecation warnings when adding ratio columns to its grouped tables. They do not affect the current results or execution; a future pandas upgrade may require full tuple column keys. These existing calculations were preserved during migration.

To intentionally regenerate the cleaned CSV from the agreed raw input:

```bash
python data/Data_Cleaning_Script.py
```

## Interpretation and remaining deliverables

The notebooks document descriptive findings and limitations. Price measures are nearly perfectly correlated, and the brand premium index has an unverified definition; neither should be treated as an independent causal explanation. Safety-feature counts are not crash-test ratings. Age comparisons do not follow the same vehicles over time and cannot establish depreciation.

Before final submission, record the exact Kaggle source URL, author, dataset version/download date, license, and editing history. Currency, price definitions, and score construction still require source confirmation; plots therefore use dataset units. Do not invent these details. The current 15-slide group presentation is in `presentation/AutoMetrics_Presentation.pptx`; it includes the Original Price vs. MSRP slide and Nafees Ahmed's full name. The final PDF report remains to be prepared, and presentation wording/source details still need team review.

Keep datasets, virtual environments, notebook checkpoints, backups, validation copies, and Microsoft Office temporary files (`~$*`) out of commits. Review explicit file selections before staging. Coordinate notebook changes with teammates and review the integration branch before merging into main.
