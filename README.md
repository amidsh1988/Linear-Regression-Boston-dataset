# Linear Regression — Boston Housing Dataset

This repository contains a Jupyter Notebook demonstrating linear regression workflows with scikit-learn. It begins with a small synthetic example and then applies linear regression techniques to the Boston housing dataset.

## Notebook contents

1. **Simple linear regression** — fit a linear model to a small set of sample observations and visualize the fitted line.
2. **Boston dataset exploration** — load the dataset and create a pandas DataFrame containing the input features and target price.
3. **Linear regression model** — split the data into training and testing subsets, fit a model, and generate predictions.
4. **Model evaluation** — calculate Mean Squared Error (MSE) for the predictions.
5. **Feature subset experiment** — fit a model using two selected input features and compare its MSE with the model using the full feature set.
6. **K-fold cross-validation** — calculate cross-validation scores using 5 and 10 folds.
7. **Lasso regression** — demonstrate L1 regularization and visualize the resulting coefficients.
8. **Ridge regression** — demonstrate L2 regularization on a train/test split.

## Dataset and compatibility

The notebook uses `sklearn.datasets.load_boston`. The Boston Housing dataset was deprecated in scikit-learn 1.0 and removed in scikit-learn 1.2. The notebook also uses the `normalize` parameter in Lasso and Ridge, which was deprecated in scikit-learn 1.0 and removed in scikit-learn 1.2.

For that reason, the dependency file pins an older scikit-learn version compatible with the APIs used in the original notebook. The notebook itself is intentionally left unchanged.

## Requirements

- Python 3.7
- NumPy
- pandas
- Matplotlib
- scikit-learn
- Jupyter Notebook

## Installation

It is recommended to create a virtual environment with Python 3.7, then install the pinned dependencies:

```bash
python -m pip install -r requirements.txt
```

## Run

Open `Linear Regression algorithm.ipynb` in Jupyter Notebook and run the cells in order.

```bash
jupyter notebook
```

## Notes

- The reported MSE and cross-validation values are outputs from the notebook's existing execution, not guarantees for other environments.
- This repository documents the original educational experiment. The notebook code and algorithm have not been modified.

## Author

Amid Seyedhashemi — [@amidsh1988](https://github.com/amidsh1988)
