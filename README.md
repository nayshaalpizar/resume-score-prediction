# Resume Score Prediction (ATS Criteria)

Final project for Introduction to Data Science, Universidad Fidélitas. Team of 5 (2026).

## Problem
Applicant Tracking Systems (ATS) help companies filter resumes. In this project, we predict a resume score (`final_score`) from structured information, such as experience, education, skills and certifications.

## Data
A **synthetic** dataset with 6,000 resumes and 17 columns. It does not describe real people.

## Process
**1. Data checks**
- `shortlisted` was removed because it leaked the answer: it was 1 exactly when `final_score` was above 0.4.
- `similarity_score` was removed because it had the same value in every row.

**2. Cleaning and preparation**
- 34% of `certifications` values were missing. We labeled them "no certification". Using the most frequent value would have raised one certification from about 7% to 41%.
- Created `num_projects` (number of projects).
- Removed 8 columns in total and applied one-hot encoding to categories.
- Split the data into 4,800 training and 1,200 test resumes, then scaled 4 numeric variables using training data only.

**3. Modeling**
- Random Forest Regressor with 200 trees.

## Results
| Metric (test set) | Value |
|---|---|
| R² | 0.75 |
| RMSE | 0.096 |
| MAE | 0.081 |

The most important variables were experience match (0.50) and skill match (0.18).

## Findings
- Resumes with certifications had a higher average score (0.56) than resumes without them (0.49).
- The average score increased with the number of projects: 0.49 (1), 0.53 (2) and 0.59 (3).
- Scores were very similar across job roles.

These are associations, not proof of cause.

## Limitations
The data is synthetic, so the results may not apply to real resumes. A large part of the score depends on the experience, skill and education match variables.

These results come from synthetic data, so they may not apply to real resumes.

## How to run
1. Open `Proyecto.ipynb` in Google Colab.
2. Upload the dataset `ats_resume_dataset_elite_v3.csv` (not included in this repository).
3. Select **Runtime → Run all**.
