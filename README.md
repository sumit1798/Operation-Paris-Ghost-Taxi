
# Operation Paris: The Ghost Taxi

## Project Overview

This project analyses taxi movement data from Paris to identify unusual taxi activity, investigate possible meeting patterns, and predict the distance travelled by taxis in the following hour.

## Project Structure

- `notebook.ipynb` - Complete data analysis, feature engineering, model training and prediction.
- `requirements.txt` - Required Python libraries.
- `submission.csv` - Final predictions.
- `Report.pdf` - Final project report.

## Machine Learning Approach

- Data cleaning and exploratory data analysis.
- Investigation of unusual taxi movement patterns.
- Feature engineering using historical taxi activity.
- Chronological train-validation split.
- Comparison of multiple regression models.
- Final prediction using CatBoost.

## Final Model

CatBoost Regressor

- Depth: 6
- Learning rate: 0.04
- Iterations: 327
- Loss function: MAE
- Random seed: 42

## Validation Performance

- Baseline MAE: 8.645
- CatBoost validation MAE: 6.571
- Improvement over baseline: approximately 24%

## How to Run

1. Clone or download this repository.
2. Install the required dependencies:

   `pip install -r requirements.txt`

3. Place the required dataset files in the location expected by the notebook.
4. Open and run `notebook.ipynb` from beginning to end.

## Author

Individual Machine Learning Project
