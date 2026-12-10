# resume-score-prediction
Random Forest model that predicts resume scores using synthetic data (team project).

Problem
Predict the score of a resume from structured variables.

Data
A synthetic dataset of 6,000 resumes. It does not describe real people.

Methods
Exploratory analysis with boxplots and tables
Removed shortlisted because of data leakage: it matched a score threshold in 100% of records
Fixed a categorical imputation that would have changed one certification from about 7% to about 41%
One-hot encoding, removed 8 non-predictive columns, created 1 feature (number of projects)
Scaled 4 numeric variables, fitting the scaler on training data only
Random Forest Regressor with 200 trees
Results (test set of 1,200 resumes)
Metric	Value
R²	0.75
RMSE	0.096
MAE	0.081

These results come from synthetic data, so they may not apply to real resumes.

How to run
Open Proyecto.ipynb in Google Colab.
Upload the dataset: "ats_resume_dataset_elite_v3.csv".
Select Runtime → Run all.
