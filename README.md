# AutoMetrics

CSC 3780 - Fundamentals of Data Science group project.

**Research question: Why are some car brands more expensive than others?**

We explore how vehicle brand, body type, performance, listed safety features, and age relate to prices in an edited Kaggle automotive dataset. Original price is our main price measure; MSRP provides an additional comparison. The analysis uses descriptive statistics and visualizations, not predictive models.

## Notebooks

| Notebook | Description |
| --- | --- |
| `01_dataset_exploration.ipynb` | Dataset inspection, missing values, duplicates, summary statistics, and general price relationships. |
| `02_brand_price_comparison.ipynb` | Brand-price comparisons, SUV/sedan comparisons, and median MSRP by brand. |
| `03_price_measure_comparison.ipynb` | Original price versus MSRP, price differences, and MSRP relationships with vehicle characteristics. |
| `04_brand_feature_comparison.ipynb` | Luxury/mainstream feature comparisons, prices within power-to-weight groups, and dataset limitations. |

## Dataset files

The dataset contains 100,000 rows and 26 columns. Both the original working dataset and the processed dataset are included in the project submission.

| File | Location |
| --- | --- |
| Original working CSV | `data/raw/cars_dataset.csv` |
| Processed CSV | `data/processed/cars_dataset_cleaned.csv` |

All four notebooks read the processed CSV. After extracting the submitted ZIP file, keep the existing folder structure unchanged so the relative file paths work correctly.

No additional dataset downloads or changes to file paths are required.




## Install packages

Python 3.12 was used for project verification. The required Python packages are listed in `requirements.txt`.

After extracting the ZIP file, open a terminal in the project directory and follow the instructions below.


From the project directory:

```bash
python -m venv .venv
```

Activate the environment:

- macOS/Linux: `source .venv/bin/activate`
- Windows PowerShell: `.venv\Scripts\Activate.ps1`

Then install the packages:

```bash
python -m pip install -r requirements.txt
```

## Reproduce data cleaning

The cleaning script trims surrounding whitespace, treats blank text as missing, and removes exact duplicate rows. It preserves all columns and leaves missing prices and other unknown values unfilled. It reports data-quality counts without automatically removing unusual prices.

With the original CSV in place, run from the project directory:

```bash
python data/Data_Cleaning_Script.py
```

**This replaces `data/processed/cars_dataset_cleaned.csv`.** Run it only when intentionally regenerating the processed file. It never overwrites the original CSV. If the agreed processed CSV is already available, skip this step.

## Run the notebooks

With the virtual environment active, start Jupyter from the notebooks directory:

```bash
cd notebooks
jupyter notebook
```

Open notebooks 01 through 04 in order. Select the project's virtual environment as the kernel, then restart the kernel and run all cells in each notebook. Keep the notebook working directory set to `notebooks/` so all relative data paths resolve correctly.

Each notebook loads its own data. Notebook 04 also saves three graphs under `figures/`. Running the analysis does not modify the datasets.

## Limitations

- Results describe associations, not causal effects or real-market pricing rules.
- Missing prices are preserved; calculations use available values.
- Currency, collection methods, and score definitions remain unverified. Prices are labeled in dataset units.
- Some patterns raise concerns about possible synthetic data but do not establish its origin.
- Luxury/mainstream groups are manually defined. Safety-feature counts are not crash-test ratings, and age comparisons do not measure depreciation.
