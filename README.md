<p align="center"><img src="docs/images/banner.jpg" alt="Labour productivity prediction banner" width="100%"></p>

# Labour productivity prediction

Predicts labour productivity (hours per unit) for cabinet installation work, comparing an ant-colony-optimised neural network (ACO-MLPNN) with four standard regressors.

<p align="center"><img src="docs/images/how-it-works.png" alt="How Labour productivity prediction works" width="100%"></p>

## Data

`Cabinet-Project_Regression.csv`: 2,062 records, six inputs, target in hours per unit. Split 80 / 20 into 1,649 training and 413 test records.

## Results

<p align="center"><img src="docs/images/results.png" alt="Labour productivity prediction results" width="100%"></p>

| Model | Test MAE | Test R² |
| --- | --- | --- |
| Ridge regression | 0.12 | 0.99999 |
| Random forest | 0.22 | 0.99999 |
| ACO-MLPNN (proposed) | 0.47 | 0.99992 |
| ANN without ACO | 6.76 | 0.996 |
| Multiple regression | 16.50 | 0.982 |

**These scores need a second look.** A plain ridge regression reaching R² 0.99999 means one of the inputs is almost a linear copy of the target. Before the numbers are quoted, that feature should be found and removed and the models retrained; the ranking may change.

## What is in this repository

| File | Purpose |
| --- | --- |
| `Updated_Reviewed_Labour_Productivity_Final_Code.ipynb` | Exploration, preprocessing, the five models and their comparison |
| `Cabinet-Project_Regression.csv` | Dataset |

## Author

Muhammad Umer Khan, [Neurals Solutions](https://neuralssolutions.com) · [Kaggle](https://www.kaggle.com/mehmedumer0028)
