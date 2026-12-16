<p><a href="https://github.com/harshitha-venkatesh-2204"><img src="https://raw.githubusercontent.com/harshitha-venkatesh-2204/harshitha-venkatesh-2204/main/assets/strip.svg" width="100%" alt="Harshitha Venkatesh"></a></p>

# House price prediction

<p><img src="https://img.shields.io/badge/Notebook-cfc8e3?style=flat-square" alt="Notebook"> <img src="https://img.shields.io/badge/Python-f4e4a6?style=flat-square" alt="Python"> <img src="https://img.shields.io/badge/scikit--learn-bfe3cb?style=flat-square" alt="scikit-learn"> <img src="https://img.shields.io/badge/pandas-bfe3cb?style=flat-square" alt="pandas"> <img src="https://img.shields.io/badge/Matplotlib-bfe3cb?style=flat-square" alt="Matplotlib"></p>

A notebook that predicts the median house value of California districts and compares linear regression, a decision tree and a random forest.

## Overview

1. Download the California housing data and examine it.
2. Split it into training and test sets, stratified by income band, with 20% held out.
3. Build a preprocessing pipeline: median imputation, added ratio features such as rooms per household, scaling and one hot encoding.
4. Compare three models with 10 fold cross validation.
5. Tune the random forest with a grid search, then score the best model once on the test set.

## Contents

| File | Description |
| --- | --- |
| `HousePricePrediction.ipynb` | The notebook, with its outputs saved |
| `HousePricePrediction.html` | The same notebook exported to HTML |
| `Datasets/Housing/` | A copy of the data, as `housing.csv` and `housing.tgz` |

## How to run

```bash
pip install numpy pandas scipy scikit-learn matplotlib seaborn six jupyter
jupyter notebook HousePricePrediction.ipynb
```

When it runs, the notebook downloads `housing.tgz` from the `ageron/handson-ml2` repository on GitHub into `datasets/housing/`.

## Results

Root mean squared error in US dollars, taken from the outputs saved in the notebook.

| Model | Mean RMSE over 10 folds | Standard deviation |
| --- | --- | --- |
| Linear regression | 69,104.08 | 2,880.33 |
| Decision tree | 71,589.01 | 2,601.63 |
| Random forest | 50,382.65 | 2,174.77 |

The grid search picked 30 trees with 8 features per split. That model scored an RMSE of 47,720.35 on the test set, with a 95% confidence interval of 45,730.68 to 49,630.32.

---

<sub>Part of <a href="https://github.com/harshitha-venkatesh-2204">Harshitha Venkatesh's work on GitHub</a>.</sub>
