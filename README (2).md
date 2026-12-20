# Wine Classification with Logistic Regression

A beginner-friendly Machine Learning project that explores the Wine dataset and predicts the wine class (1, 2, or 3) using **Logistic Regression**.

## Project Overview

The dataset contains **178 samples** and **14 columns**:
- `Wine`: target class (1, 2, or 3)
- 13 numeric features describing chemical properties, such as `Alcohol`, `Malic.acid`, `Ash`, `Mg`, `Phenols`, `Flavanoids`, `Color.int`, and `Proline`

The project uses supervised learning for a multiclass classification task.

## What This Notebook Does

The `wine.ipynb` notebook includes:

1. Loading the CSV dataset with Pandas
2. Exploring the data with `head()` and `describe()`
3. Visualizing feature correlations with a Seaborn heatmap
4. Plotting class distribution using Plotly Pie and Bar charts
5. Plotting the `Alcohol` feature as a line chart
6. Separating input features (`X`) and target labels (`y`)
7. Splitting the data into training and testing sets with `train_test_split`
8. Training a Logistic Regression classifier
9. Evaluating predictions with Accuracy, Confusion Matrix, and Classification Report
10. Predicting a class for a manually entered sample

## Model Evaluation

In one recorded run, the model achieved:

- **Accuracy:** 97.22%
- **Correct predictions:** 35 out of 36 test samples

These results are from a single train/test split, so they may vary with a different split or setup. They do not guarantee the same performance on unseen real-world data.

## Installation

Python 3 is required. Install the project dependencies:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn plotly jupyter
```

## Run the Project

Keep `wine.ipynb` and `wine.csv` in the same folder, then launch Jupyter:

```bash
jupyter notebook
```

Open `wine.ipynb` and run the notebook cells.

## Predict a New Sample

The notebook includes an example of manually entering 13 feature values and asking the trained model to predict the class.

**Important:** Enter values in the exact same order as the model's feature columns:

1. `Alcohol`
2. `Malic.acid`
3. `Ash`
4. `Acl`
5. `Mg`
6. `Phenols`
7. `Flavanoids`
8. `Nonflavanoid.phenols`
9. `Proanth`
10. `Color.int`
11. `Hue`
12. `OD`
13. `Proline`

## Libraries

- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Plotly
- Jupyter Notebook

## Possible Improvements

- Add `stratify=y` to the train/test split to preserve class proportions
- Use `StandardScaler` in a Scikit-learn Pipeline
- Evaluate with cross-validation
- Plot the Confusion Matrix as a heatmap
- Compare Logistic Regression with KNN, Decision Tree, and SVM

## Repository Files

```text
.
├── wine.ipynb
├── wine.csv
└── README.md
```

## License

This repository is intended for educational and learning purposes. Check the original dataset's license/terms before redistributing it.
