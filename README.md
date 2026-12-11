# Predict-Students-Dropout-and-Academic-Success

The project predicts whether a university student will drop out, remain enrolled or graduate, using real records of 4,424 students. It compares a baseline with three classification algorithms: Logistic Regression, Random Forest and Gradient Boosting.

Source: https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success

| File | Description |
| --- | --- |
| `Predict_Students_Dropout_and_Academic_Success.ipynb` | The full notebook: loading, EDA, pre-processing, modelling, cross-validation, tuning and evaluation |
| `data.csv` | The dataset (see [Dataset](#dataset) below) |
| `README.md` | This file |

## Dataset
 
**Predict Students' Dropout and Academic Success**, UCI Machine Learning Repository.
 
- **Source:** https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success
- **DOI:** https://doi.org/10.24432/C5MC89
- **Licence:** Creative Commons Attribution 4.0 International (CC BY 4.0)
- **Size:** 4,424 students, 36 features and 1 target column
- **Target:** `Target`, with three classes: `Dropout` (32.1%), `Enrolled` (17.9%) and `Graduate` (49.9%)
 
The data was collected at the Polytechnic Institute of Portalegre, Portugal. It covers enrolment details, demographic and socio-economic information, first- and second-semester academic results, and national economic indicators.
 
> **Note:** the CSV file uses **semicolons** as separators, so it must be read with `sep=';'`.
 
**Citation:** Realinho, V., Vieira Martins, M., Machado, J. and Baptista, L. (2021) *Predict Students' Dropout and Academic Success* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5MC89
 
## Requirements
 
- Python 3.10 or later
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
 
Install them with:
 
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```
 
All of these are already installed in Google Colab.

### Open With Google Colab (as used for this project)
 
1. Upload `data.csv` to your Google Drive, in a folder such as `MyDrive/CMP6202/datasets/`.
2. Open the notebook in [Google Colab](https://colab.research.google.com/) (**File → Upload notebook**).
3. Run the cell that mounts Google Drive and allow access when prompted.
4. If your folder is different, change `DATA_PATH` to match:
   ```python
   DATA_PATH = "/content/drive/MyDrive/CMP6202/datasets/"
   ```
5. Select **Runtime → Run all**.

## Method overview
 
1. **Loading and checks:** read the CSV, then check shape, data types, missing values (none) and duplicates (none).
2. **Feature engineering:** added a first-semester **pass rate** (units approved ÷ units enrolled), set to 0 for students who enrolled on 0 units.
3. **Train/test split:** 80/20, stratified by `Target`, `random_state=42`. Exploratory analysis uses the **training set only** to avoid data leakage.
4. **Exploratory data analysis:** class balance, distributions, outcomes by scholarship, fee status, course, age and pass rate, and a Spearman correlation heatmap.
5. **Pre-processing:**
   - One-hot encoding of the 9 integer-coded categorical columns, fitted on the training set only (`handle_unknown='ignore'`).
   - Standard scaling for Logistic Regression, fitted on the training set only.
6. **Modelling:**
   - Baseline: `DummyClassifier` (always predicts the most frequent class)
   - Logistic Regression
   - Random Forest
   - Gradient Boosting
7. **Evaluation:**
   - 5-fold stratified cross-validation on the training set
   - Classification reports and confusion matrices on the held-out test set
   - Random Forest feature importance
8. **Tuning:**
   - `GridSearchCV` for Logistic Regression and Random Forest
   - `RandomizedSearchCV` for Gradient Boosting
   - Each tuned model is re-evaluated on the test set
 
## Results summary
 
Test-set results of the default models (885 students):
 
| Model | Accuracy | Macro F1 | Dropout recall |
| --- | --- | --- | --- |
| Baseline (most frequent) | 0.499 | 0.222 | 0.000 |
| Logistic Regression | 0.749 | 0.672 | 0.754 |
| Random Forest | 0.777 | 0.688 | 0.782 |
| Gradient Boosting | 0.759 | 0.681 | 0.743 |
 
**Key findings:**
- All three models clearly outperform the baseline.
- Academic progress in the first year (units passed and pass rate) is the strongest predictor of dropout, followed by tuition fee status.
- The `Enrolled` class is the hardest to predict.
- Tuning made only small differences, suggesting performance is limited mainly by the data rather than by model settings.
 
Full results and discussion are in the accompanying report.
 
## Author
 
Jayden Paul, BSc Computer Science, Birmingham City University
 
