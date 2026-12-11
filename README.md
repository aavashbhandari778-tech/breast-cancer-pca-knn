# Breast Cancer Classification with k-Nearest Neighbours and Principal Component Analysis

k-nearest neighbours classifies breast tumours as malignant or benign on the Wisconsin Diagnostic Breast Cancer data, with and without PCA.

![Python](https://img.shields.io/badge/python-3.13-blue) ![Licence](https://img.shields.io/badge/licence-MIT-green)

## Abstract

This project classifies breast tumours as malignant or benign from 30 cell-nucleus features of the Wisconsin Diagnostic Breast Cancer (WDBC) dataset (569 rows). Features are standardised, and k-nearest neighbours (k = 5) is trained on all 30 features and on the first 10 principal components. On a 70 / 30 split (171 test rows), accuracy was 0.9591 with all features and 0.9649 with 10 principal components, so the reduced representation kept the classification performance. The notebook was re-run on 11 December 2026 and matched the saved results. The dataset is small and comes from one institution, and the model is not a diagnostic tool.

## Problem statement

The task is binary classification: predict whether a tumour is malignant or benign from 30 features computed from a digitised image of a fine needle aspirate.

## Dataset

Wisconsin Diagnostic Breast Cancer (WDBC) [1], used as a CSV copy (`data.csv`, 569 rows, columns `id`, `diagnosis` and 30 features). Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (UCI original). The data is not redistributed here; see [`data/README.md`](data/README.md).

## Methodology

- Standardisation of all features.
- k-NN (k = 5) on all 30 features.
- k-NN (k = 5) on the first 10 principal components.

## Evaluation protocol

70 / 30 split (398 / 171 rows). Metrics: accuracy, per-class precision and recall.

## Results

Cell numbers count from 1.

Table 1. Results on held-out data, copied from the saved notebook outputs.

| Model | Result | Notebook cell |
|---|---|---|
| k-NN, 30 features | Accuracy 0.9591 | 12 |
| k-NN, 10 principal components | Accuracy 0.9649 | 17 |

Re-run on 11 December 2026 with the versions in `requirements.txt`; the accuracies matched the saved outputs.

## Discussion and limitations

- The test set has 171 rows, so small differences in accuracy are within run-to-run noise.
- The model is not intended for clinical use.

## How to reproduce

1. Clone the repository and create an environment with Python 3.13.
2. `pip install -r requirements.txt`
3. Obtain the data as described in [`data/README.md`](data/README.md).
4. Run `notebooks/01_breast_cancer_pca_knn.ipynb` from top to bottom. In Google Colab the first code cell asks you to upload `data.csv`; when running locally, replace that cell with `df = pd.read_csv("data.csv")`. Runs on a laptop CPU in under a minute.

## Project structure

```
breast-cancer-pca-knn/
├── README.md
├── LICENSE
├── CITATION.cff
├── requirements.txt
├── notebooks/
│   └── 01_breast_cancer_pca_knn.ipynb
├── data/
│   └── README.md
└── results/
    └── metrics.md
```

## References

1. Wolberg, W., Mangasarian, O., Street, N., & Street, W. (1993). *Breast Cancer Wisconsin (Diagnostic)* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5DW2B

## Author

Aavash Bhandari, AI & Big Data, College of Global AI Convergence, Seoul Christian University.

## Licence

The code is released under the [MIT License](LICENSE). The WDBC dataset keeps its own licence (CC BY 4.0) and is not included here.
