# Project Report: Phishing Website Detection Using Machine Learning

## 1. Abstract
This project develops a supervised machine-learning workflow to classify website records as phishing or legitimate using the UCI Phishing Websites benchmark dataset. Three classifiers—Logistic Regression, Decision Tree and Random Forest—are trained and compared. The workflow includes exploratory data analysis, data preparation, stratified splitting, five-fold cross-validation, hyperparameter tuning, final evaluation and model persistence.

## 2. Problem statement
Phishing websites imitate legitimate online services and may attempt to obtain sensitive information. The objective of this academic project is to study whether engineered website characteristics can help a classifier distinguish phishing records from legitimate records.

## 3. Dataset
- Name: UCI Phishing Websites
- UCI dataset ID: 327
- Records: 11,055
- Input features: 30
- Task: Binary classification
- Original target: `Result`
- Original labels: `-1` = phishing; `+1` = legitimate
- Project target mapping: `1` = phishing; `0` = legitimate

Dataset source: https://archive.ics.uci.edu/dataset/327/phishing+websites

## 4. Methodology
1. Load the dataset through the UCI repository interface.
2. Inspect columns, data types, class counts, missing values and duplicates.
3. Explore class balance and feature distributions.
4. Separate predictors from the target and remove duplicate records.
5. Split data into 80% training and 20% testing with stratification.
6. Train Logistic Regression, Decision Tree and Random Forest pipelines.
7. Evaluate baseline models using accuracy, precision, phishing recall, F1-score, classification reports and confusion matrices.
8. Run stratified five-fold cross-validation on training data.
9. Tune model hyperparameters with GridSearchCV and F1 scoring.
10. Select the model with the best mean cross-validation F1-score and evaluate it on the held-out test set.
11. Save the fitted model pipeline using Joblib.
12. Demonstrate predictions for new rows of 30 engineered features.

## 5. Software and libraries
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, UCI ML Repository Python package, Joblib, Jupyter/Google Colab and Gradio.

## 6. Results
Run the notebook and insert the actual values printed by the evaluation cells. No metric values are pre-filled because they must come from the completed experiment.

| Model | Accuracy | Precision | Phishing Recall | F1-score |
|---|---:|---:|---:|---:|
| Logistic Regression | Fill after run | Fill after run | Fill after run | Fill after run |
| Decision Tree | Fill after run | Fill after run | Fill after run | Fill after run |
| Random Forest | Fill after run | Fill after run | Fill after run | Fill after run |
| Selected tuned model | Fill after run | Fill after run | Fill after run | Fill after run |

Attach the confusion matrix plots, cross-validation table and best hyperparameter settings from the notebook.

## 7. Conclusion
The project provides an end-to-end and reproducible comparison of three supervised classifiers on a public phishing-website feature dataset. The final selected model is determined from training-set cross-validation and then evaluated on a held-out test set. The actual conclusion about which model performs best must be written after running the notebook and reviewing the resulting metrics.

## 8. Limitations and future scope
The dataset contains engineered feature values rather than raw URLs. The supplied prediction interface therefore accepts 30 feature values; it is not a live URL scanner. The dataset is historical, so the results may not represent modern phishing websites. Future work could evaluate newer datasets and a separately validated URL-feature extraction component.

## 9. Reference
Mohammad, R. & McCluskey, L. (2012). *Phishing Websites* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C51W2X. License: CC BY 4.0.
