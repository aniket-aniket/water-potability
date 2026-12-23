# Water Potability Prediction

A binary classifier that predicts whether a water sample is safe to drink from nine physicochemical measurements (pH, hardness, sulfate, chloramines and others). Final project for a Pattern Recognition course.

## Approach

- **Data:** [Water Potability dataset](https://www.kaggle.com/adityakadiwal/water-potability) from Kaggle: 3,276 samples, 1,278 of them potable.
- **Preparation:** median imputation for missing pH, sulfate and trihalomethane values, standard scaling, and SMOTE on the training data to balance the classes.
- **Models:** logistic regression, k-nearest neighbors, SVM, random forest and gradient boosting, compared on a stratified 80/20 split. The random forest was then tuned with a 3-fold grid search.

## Results

Test set of 656 samples:

| Model | Accuracy | F1 (potable) | ROC AUC |
|---|---|---|---|
| Logistic regression | 0.527 | 0.467 | 0.546 |
| K-nearest neighbors | 0.601 | 0.522 | 0.614 |
| SVM (RBF) | 0.617 | 0.520 | 0.648 |
| Gradient boosting | 0.617 | 0.513 | 0.654 |
| Random forest | 0.645 | 0.497 | 0.666 |
| **Random forest, tuned** | **0.655** | **0.552** | **0.687** |

No feature has a linear correlation with potability above 0.04 in absolute value, which helps explain the modest scores. Sulfate and pH were the most important features in the tuned model. It is not accurate enough to judge real drinking water.

## Run it

1. Download `water_potability.csv` from Kaggle and put it next to the notebook.
2. Install the libraries: `pip install jupyter numpy pandas matplotlib seaborn scikit-learn imbalanced-learn`
3. Open `Water_Potability_Prediction_Run.ipynb` and run all cells.
