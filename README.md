# Diabetes Health Indicators: Predicting Diabetes Status

An applied machine-learning project using the 2015 Behavioral Risk Factor Surveillance System (BRFSS) health-indicators dataset to explore classification of respondents reporting prediabetes or diabetes versus respondents reporting no diabetes.

**Course:** IST 707 — Applied Machine Learning  
**Task:** Binary classification  
**Notebook:** [diabetes_prediction_project.ipynb](diabetes_prediction_project.ipynb)

## Project overview

The original three-level outcome (`Diabetes_012`) is transformed into a binary target: prediabetes and diabetes are grouped into the positive class, while no diabetes is the negative class. The notebook follows an end-to-end workflow from exploratory analysis through model evaluation and interpretation.

## Workflow

1. Explore dataset dimensions, data types, outcome distribution, feature distributions, and Spearman correlations.
2. Prepare the binary target, inspect missing values and duplicates, and create a stratified train/test split.
3. Train and compare Logistic Regression, Decision Tree, Random Forest, and Histogram Gradient Boosting models.
4. Use stratified five-fold cross-validation during model comparison and evaluate on a held-out test set.
5. Examine classification metrics, confusion matrix, ROC curve, and precision-recall curve.
6. Use permutation importance to explore feature contributions to model performance.

## Evaluation

The notebook considers precision, recall, F1-score, ROC-AUC, and precision-recall analysis. Since the positive class is less common, accuracy alone is not treated as a sufficient measure of performance.

## Dataset

The notebook expects `diabetes_012_health_indicators_BRFSS2015.csv`, based on the 2015 BRFSS. The dataset is **not included** in this repository. Obtain it from the original provider or its Kaggle distribution and review applicable terms before use. Place the CSV beside the notebook or update the data path in the notebook.

## Run locally

```bash
python -m venv .venv
# Activate the environment, then:
pip install -r requirements.txt
jupyter notebook
```

Place the dataset CSV in the project directory and run the notebook from top to bottom.

## Limitations and responsible use

- BRFSS responses are self-reported and may contain recall or reporting error.
- The positive class combines prediabetes and diabetes, so the model does not distinguish between them.
- Class imbalance can affect performance, particularly across classes.
- Associations and permutation importance do not establish causality.
- Findings from this survey and period may not generalize to other populations or time periods.
- This is an educational project, **not a clinical diagnostic or treatment tool**.

## Tools

Python · pandas · NumPy · Matplotlib · Seaborn · scikit-learn · Jupyter Notebook

## Author

[Ahliyah (@ahliyahh)](https://github.com/ahliyahh)
