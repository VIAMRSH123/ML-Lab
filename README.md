# ML-Lab

Machine-learning lab work, written in Python with pandas, scikit-learn, matplotlib and seaborn.
The labs go from data inspection and preprocessing, through regression, classification, clustering
and dimensionality reduction, to a spam-mail classifier in the lab exam.

This repository is submitted coursework and is kept as submitted. The notebooks are unchanged and
their stored outputs are the original ones.

## Index

Topics below are taken from the code in each notebook.

| Lab | Notebook | What it does | Data it reads | Data committed? |
|---|---|---|---|---|
| Lab-0 | [`Housing_4_2.ipynb`](Lab-0/Housing_4_2.ipynb) | First look at a housing dataset: `info()`, `describe()`, counts of `ocean_proximity`, missing values per column | `housing.csv` | No |
| Lab-1 | [`Lab_1.ipynb`](Lab-1/Lab_1.ipynb) | Preprocessing of a diabetes dataset: zeros treated as missing and filled with the median, label-encoding of categorical columns, IQR outlier removal, Min-Max scaling and standardisation | `Dataset of Diabetes .csv` | No |
| Lab-2 | [`lab_2.ipynb`](Lab-2/lab_2.ipynb) | End-to-end housing data preparation: random vs stratified split (on binned income), geographic scatter plot, correlations, derived ratio features, imputation, one-hot encoding, scaling, a custom `CombinedAttributesAdder` transformer and a full `ColumnTransformer` pipeline | `housing (1).csv` | No |
| Lab-3 | [`Lab_3.ipynb`](Lab-3/Lab_3.ipynb) | Two linear regressions: salary from experience, test score and interview score (`hiring.csv`), and company profit from R&D, administration, marketing spend and state (`1000_Companies.csv`, one-hot encoded state). Each predicts for new example inputs | `hiring.csv`, `1000_Companies.csv` | No |
| Lab-4 | [`Logistic.ipynb`](Lab-4/Logistic.ipynb) | Logistic regression of `bought_insurance` on `age`, with the fitted sigmoid curve plotted and test accuracy printed. See the note on file format below | `/content/sample_data/insurance_data.csv` | No |
| Lab-5 | [`DEcisionTrees.ipynb`](Lab-5/DEcisionTrees.ipynb) | Decision trees: an entropy-based classifier on a hand-written 10-row dataset, a classifier on iris, a classifier on a drug dataset (with confusion-matrix heatmap), and a `DecisionTreeRegressor` on petrol consumption reporting MAE, MSE and RMSE | `/content/iris (1).csv`, `/content/drug.csv`, `/content/petrol_consumption.csv` | No |
| Lab-6 | [`KNN.ipynb`](Lab-6/KNN.ipynb) | k-nearest neighbours on three datasets: iris (k = sqrt of the training size), diabetes (standardised features) and heart disease (accuracy scanned over k = 1..30) | `/content/iris (1).csv`, `/content/diabetes.csv`, `/content/heart.csv` | No |
| Lab-7 | [`Svm.ipynb`](Lab-7/Svm.ipynb) | Linear-kernel SVM on the first two iris features, with accuracy, classification report and confusion matrix | scikit-learn's built-in iris | Not needed |
| Lab-8 | [`RandomForest.ipynb`](Lab-8/RandomForest.ipynb) | Random forest (100 trees) on iris with accuracy and a confusion-matrix heatmap | scikit-learn's built-in iris | Not needed |
| Lab-9 | [`Kmeans.ipynb`](Lab-9/Kmeans.ipynb) | K-means on iris petal length and width after standardising: elbow plot for k = 1..10, then a 3-cluster fit plotted with its centres | scikit-learn's built-in iris | Not needed |
| Lab-10 | [`PCA.ipynb`](Lab-10/PCA.ipynb) | Logistic regression, SVM and random forest on a heart-disease dataset before and after PCA (keeping 95% of the variance), with accuracy comparison, confusion matrices and a variance-explained plot. The code expects a target column named `HeartDisease` | `/content/heart.csv` | No |
| Lab-exam | [`ML_Lab.ipynb`](Lab-exam/ML_Lab.ipynb) | Spam/ham mail classifier: TF-IDF features, logistic regression, training and test accuracy, and a prediction on a sample message | `/content/mail_data.csv` | No |

## Running the labs

**In Colab.** Most notebooks carry an "Open in Colab" badge pointing at this repository
(`VIAMRSH123/ML-Lab`). The paths beginning `/content/` are Colab's working directory, so upload the
needed CSV there before running the cell that reads it.

**Locally.** Install the libraries the notebooks import and open them in Jupyter:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook
```

Notebooks that read a bare filename (Labs 0 to 3) expect the CSV in the notebook's own folder.
Notebooks that read `/content/...` need either a `/content` folder at that path or the path edited
in your own copy.

## Datasets are not included

No CSV files are committed, so the notebooks that read one will not run until you supply it. The
datasets are named in the table above. Labs 7, 8 and 9 need no files because they use the iris data
that ships with scikit-learn.

## Notes on the files

- `Lab-4/Logistic.ipynb`, `Lab-5/DecisionTrees.ipynb` and `Lab-6/Iris.ipynb` are plain Python
  source saved with an `.ipynb` extension. They are not valid notebook JSON, so Jupyter, Colab and
  GitHub's notebook viewer will not open them as notebooks. Read them as text. They have not been
  run as scripts here.
- Lab-5 has two files whose names differ only in capitalisation, `DEcisionTrees.ipynb` (a real
  notebook with outputs, the one indexed above) and `DecisionTrees.ipynb` (plain Python). A
  case-insensitive filesystem such as the default on macOS or Windows cannot hold both at once.
- `Lab-6/Iris.ipynb` is the same iris k-NN code as the first section of `Lab-6/KNN.ipynb`.

## Licence

MIT, see [`LICENSE`](LICENSE).
