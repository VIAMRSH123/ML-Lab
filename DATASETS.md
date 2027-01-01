# Datasets

No data files are committed to this repository. This page records, for every dataset the notebooks
read, what the code and the stored notebook outputs show about it, so a reader can tell which file is
needed and whether the one they have is the right shape.

**Provenance and licence are mostly not recorded.** The notebooks contain no download URL, citation
or licence text for any CSV, and the repository history does not either. Where a source is not
confirmed below it says *origin not recorded in the repo - VB to fill in*. Nothing here is a guess at
the source: check the terms of whatever copy you use before redistributing it.

"Observed" facts come from the notebook code or from outputs stored in the notebook.

## Datasets needed as files

| Lab | File the code reads | Observed shape / columns | Provenance and licence |
|---|---|---|---|
| Lab-0 | `housing.csv` | 20,640 rows, 10 columns. Includes `longitude`, `latitude`, `housing_median_age`, `total_rooms`, `total_bedrooms` (207 missing), `ocean_proximity` (5 categories: `<1H OCEAN`, `INLAND`, `NEAR OCEAN`, `NEAR BAY`, `ISLAND`) | Origin not recorded in the repo - VB to fill in |
| Lab-2 | `housing (1).csv` | Same 20,640 x 10 layout as Lab-0 (`ocean_proximity` is the categorical column the pipeline one-hot encodes). The two files may be copies of one dataset, but the repo does not show that they are byte-identical | Origin not recorded in the repo - VB to fill in |
| Lab-1 | `Dataset of Diabetes .csv` (note the space before `.csv`) | 1,000 rows, 14 columns: `ID`, `No_Pation`, `Gender`, `AGE`, `Urea`, `Cr`, `HbA1c`, `Chol`, `TG`, `HDL`, `LDL`, `VLDL`, `BMI`, `CLASS` | Origin not recorded in the repo - VB to fill in |
| Lab-3 | `hiring.csv` | Columns `experience` (may hold number words such as `five`, mapped to integers in the notebook), `test_score(out of 10)`, `interview_score(out of 10)`, target `salary($)`. The code fills missing scores with the column mean | Origin not recorded in the repo - VB to fill in |
| Lab-3 | `1000_Companies.csv` | Columns `R&D Spend`, `Administration`, `Marketing Spend`, `State`, `Profit` | Origin not recorded in the repo - VB to fill in |
| Lab-4 | `/content/sample_data/insurance_data.csv` | Columns `age` and `bought_insurance` (0/1) | Origin not recorded in the repo - VB to fill in. The path is under Colab's `sample_data` folder, but the repo does not say whether the file came from there |
| Lab-5, Lab-6 | `/content/iris (1).csv` | Columns `sepal_length`, `sepal_width`, `petal_length`, `petal_width`, `species`; 3 classes (Lab-5's stored confusion matrix sums to 30 test rows at an 80/20 split, so 150 rows) | Origin not recorded in the repo - VB to fill in. This is a CSV file, not the scikit-learn copy used in Labs 7-9 |
| Lab-5 | `/content/drug.csv` | All columns are label-encoded; the last column is the target with 5 classes (stored confusion matrix sums to 40 test rows) | Origin not recorded in the repo - VB to fill in |
| Lab-5 | `/content/petrol_consumption.csv` | Columns `Petrol_tax`, `Average_income`, `Paved_Highways`, `Population_Driver_licence(%)`, and a last column used as the regression target (the code comments call it `Petrol_Consumption`) | Origin not recorded in the repo - VB to fill in |
| Lab-6 | `/content/diabetes.csv` | Last column is the binary target; the stored confusion matrix sums to 154 test rows at an 80/20 split, so about 768 rows. This is a different dataset from Lab-1's | Origin not recorded in the repo - VB to fill in |
| Lab-6 | `/content/heart.csv` | Has a column named `target`; the stored classification report covers 61 test rows at an 80/20 split, so about 303 rows | Origin not recorded in the repo - VB to fill in |
| Lab-10 | `/content/heart.csv` | 918 rows, 12 columns: `Age`, `Sex`, `ChestPainType`, `RestingBP`, `Cholesterol`, `FastingBS`, `RestingECG`, `MaxHR`, `ExerciseAngina`, `ST_Slope`, ... and the target `HeartDisease` | Origin not recorded in the repo - VB to fill in |
| Lab-exam | `/content/mail_data.csv` | 5,572 rows, 2 columns: `Category` (`ham` / `spam`) and `Message`. Split 4,457 train / 1,115 test | Origin not recorded in the repo - VB to fill in |

### Two different files are both called `heart.csv`

Lab-6 (`KNN.ipynb`) drops a column named `target`. Lab-10 (`PCA.ipynb`) expects a column named
`HeartDisease` and has 918 rows. These cannot be the same file, so if you run both labs keep the two
copies in separate folders or rename them.

## Datasets that need no file

| Lab | Source | Confirmed by |
|---|---|---|
| Lab-7, Lab-8, Lab-9 | The iris data bundled with scikit-learn | The notebooks call `datasets.load_iris()` / `load_iris()`. It ships with scikit-learn, so nothing has to be downloaded. Refer to scikit-learn's own documentation for the dataset's description and licensing |
| Lab-5 (first section) | A 10-row table typed into the notebook as a Python dictionary (`a1`, `a2`, `a3`, `Classification`) | The data is in the notebook source itself |

## For the repository owner

To finish this page, fill in the "Provenance and licence" column for each file above with the real
download source and its licence, and decide whether any file is small and freely redistributable
enough to commit. Until then the labs that read CSVs cannot be re-run from this repository alone.
