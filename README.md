# Phishing Website Detection Using Machine Learning

**MCA project | Binary classification | UCI Phishing Websites dataset**

## Included files
- `Phishing_Website_Detection_Project.ipynb` — complete Google Colab/Jupyter notebook.
- `PROJECT_REPORT.md` — project overview, methodology, evaluation plan and result table template.
- `requirements.txt` — Python dependencies.
- `.gitignore` — excludes generated model and temporary files.

## Project workflow
1. Load the official UCI dataset (ID 327).
2. Inspect dataset shape, columns, class counts, missing values and duplicates.
3. Perform exploratory data analysis and visualizations.
4. Prepare features and target.
5. Create an 80:20 stratified train/test split.
6. Train Logistic Regression, Decision Tree and Random Forest.
7. Compare accuracy, precision, phishing recall, F1-score and confusion matrices.
8. Run 5-fold stratified cross-validation.
9. Tune all three models using `GridSearchCV`.
10. Select the best model using mean cross-validation F1-score and evaluate it on the untouched test set.
11. Save the fitted preprocessing/model pipeline with Joblib.
12. Predict new feature records and launch an optional Gradio form.

## Run in Google Colab
1. Download and extract this ZIP.
2. Open Google Colab: https://colab.research.google.com/
3. Choose **File → Upload notebook** and upload `Phishing_Website_Detection_Project.ipynb`.
4. Choose **Runtime → Run all**.
5. The first installation cell installs dependencies. The dataset-loading cell downloads the UCI dataset, so internet access is required.
6. Wait until all cells finish. The final model file `phishing_detection_pipeline.joblib` is created in the notebook working directory.
7. The optional Gradio cell displays a local form in the notebook session.

## Run locally
```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```
Open the notebook and run all cells.

## Dataset and label mapping
The notebook uses the **UCI Phishing Websites** dataset (11,055 records, 30 input features). The original target field `Result` is mapped as:
- `-1` → `1` → Phishing
- `+1` → `0` → Legitimate

The 30 feature columns retain their original dataset encodings. Do not assume every feature is a simple binary variable; values such as `-1`, `0`, and `1` are meaningful.

Official source: https://archive.ics.uci.edu/dataset/327/phishing+websites  
Citation: Mohammad, R. & McCluskey, L. (2012). *Phishing Websites* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C51W2X.  
License: CC BY 4.0. Please retain attribution when reusing the dataset.

## Important limitations
- This is a benchmark ML project using pre-extracted website features. The form does **not** accept a raw URL and does not visit or scan a live website.
- The dataset is historical and model performance on it does not guarantee performance against current phishing techniques.
- A model prediction is not proof that a website is safe or unsafe. Do not enter passwords or personal information into suspicious websites.
- Run the notebook before submission and use the actual generated metrics in your report. Do not invent accuracy values or screenshots.
