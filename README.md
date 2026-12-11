# Predicting Product Demand in Amazon Fashion E-commerce Using a Composite Demand Score and Tree Ensembles

Code and data for the paper by **Rafaella Cardoso Martins** (Middlesex University Dubai).

Amazon does not publish sales volumes. This project builds a composite **Demand Score** from three public signals (recent purchases, rating count and best-sellers rank) and predicts it for 700 Amazon fashion products using product-page and review information only. A baseline, Linear Regression, Random Forest and Extra Trees are compared with **nested five-fold cross-validation**, and the predictions are used for **ABC inventory classification**.

## Contents

| File | Description |
|---|---|
| `demand_score_amazon.ipynb` | Full pipeline, with outputs. Sections 1–3: data understanding and preparation. Section 4: nested cross-validation, significance tests, figures, ABC classification and robustness. Section 5: final KPI weights and descriptive statistics. |
| `data/products.csv` | 728 product listings |
| `data/reviews.csv` | 6,327 customer reviews |
| `requirements.txt` | Python packages |

## Main results (mean ± SD over 5 outer folds)

| Model | R² | Accuracy (High/Low) | ROC-AUC |
|---|---|---|---|
| Baseline (mean) | 0.000 ± 0.000 | 0.501 ± 0.024 | 0.500 ± 0.000 |
| Linear Regression | 0.633 ± 0.090 | 0.764 ± 0.040 | 0.867 ± 0.047 |
| Random Forest | 0.655 ± 0.059 | 0.769 ± 0.041 | 0.873 ± 0.033 |
| Extra Trees | 0.677 ± 0.080 | 0.767 ± 0.034 | 0.872 ± 0.031 |

Final KPI weights (recent purchases, rating count, best-sellers rank): **0.1, 0.7, 0.2**.

## How to run

1. Clone the repository, or open the notebook in Google Colab and upload the `data/` folder.
2. Install the packages: `pip install -r requirements.txt`
3. Run all cells. The nested cross-validation takes about 12 minutes on a standard Colab CPU (2 cores). Figures are saved to `figures/`.

All random steps use the seed 42. Original environment: Google Colab, Python 3.13, scikit-learn 1.6.1, pandas 2.2.3.

## Data

The data come from the public Kaggle dataset *Amazon E-commerce Products & Reviews Dataset* (AlokTheDataGuy, 2025), released under the MIT licence:
https://www.kaggle.com/datasets/lazylad99/amazon-e-commerce-product-and-review-dataset

The products were collected on 10–11 March 2025.

## Citation

Martins, R. C. (2026). *Predicting product demand in Amazon fashion e-commerce using a composite Demand Score and tree ensembles* [Manuscript submitted for publication]. Middlesex University Dubai.
