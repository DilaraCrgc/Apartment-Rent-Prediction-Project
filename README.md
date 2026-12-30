# Apartment Rent Prediction (FEE308 Data Mining Final Project)

Predicting the monthly rent of U.S. apartments from size, rooms, amenities and location (supervised regression).

**Team RentPredictors (Group 11)**

- Dilara Curguc (23040102038)
- Ihsan Cemal Cinarsoy (23040102049)

## Dataset

[Apartment for Rent Classified](https://archive.ics.uci.edu/dataset/555/apartment+for+rent+classified), UCI Machine Learning Repository, CC BY 4.0. We use the 100K file (99,492 rows, 22 columns).

If the CSV is not in the repository, download the ZIP from the link above and put `apartments_for_rent_classified_100K.csv` into the `data/` folder.

## Setup

Python 3.15 was used.

```bash
python -m pip install -r requirements.txt
```

## Run order

Open the project folder and use **Run All** in this order:

1. `IhsanCemalCinarsoy_23040102049_RentPredictors_FEE308_1.ipynb`: data dictionary, cleaning, shared features, train/test split, CV folds and EDA. It writes the files in `data/` that the modelling notebooks read.
2. `IhsanCemalCinarsoy_23040102049_RentPredictors_FEE308_2.ipynb`: Ihsan's modelling path with filter feature selection (mutual information).
3. `DilaraCurguc_23040102038_RentPredictors_FEE308_1.ipynb`: Dilara's modelling path with embedded feature selection (Lasso).

Notebooks 2 and 3 do not depend on each other. Each of them takes about 5 minutes on a 16-thread laptop.

## Evaluation setup

- The same unit is often posted several times. All listings with the same location, size and rooms are kept on one side of the 80/20 split and in one CV fold.
- `data/split_indices.csv` stores the split and the 5 shared folds (`cv_fold`, -1 for test rows). `row_index` is the row number in the raw CSV.
- Preprocessing and feature selection are fitted inside each fold with a scikit-learn `Pipeline`.
- Primary metric: MAE. Secondary metrics: RMSE, R², MAPE.
- All random seeds are 42.

## Folders

- `data/`: raw data, cleaned train/test files and split indices
- `figures/`: figures saved by the notebooks
- `results/`: model result tables

## Report and slides

- `IhsanCemalCinarsoy_23040102049_RentPredictors_FEE308_ProjectReport.docx`: project report
- `IhsanCemalCinarsoy_23040102049_RentPredictors_FEE308_Presentation.pptx`: slides for the video
