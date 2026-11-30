# Explainable Heart Disease Risk Prediction Using Classical ML

A machine learning project that uses clinical attributes from the UCI Heart Disease – Cleveland processed dataset to predict whether heart disease is present or absent. The project compares five classical machine learning models and identifies important features influencing predictions.

> **Disclaimer:** This is an educational project, not a clinically validated diagnostic tool. It should not be used for medical diagnosis or treatment decisions.

## Project Team

- **Ravi Ranjan**
- **Shivam Gupta**

## Project Objective

The objective is to predict the presence or absence of heart disease using 13 clinical input features and identify the features that influence the model's predictions.

The original dataset contains target values from 0 to 4. For this project, the target was converted into binary classification:

- `0` – Heart Disease Absent
- `1–4` – Heart Disease Present (converted to `1`)

## Dataset Description

- **Dataset:** UCI Heart Disease – Cleveland Processed Dataset
- **Total Records:** 303
- **Input Features:** 13
- **Target:** Presence or absence of heart disease

### Class Distribution

| Class | Records | Percentage |
|---|---:|---:|
| Heart Disease Absent (0) | 164 | 54.1% |
| Heart Disease Present (1) | 139 | 45.9% |

The dataset is fairly balanced between the two classes.

### Input Features

The dataset contains the following 13 clinical attributes:

1. Age
2. Sex
3. Chest Pain Type (cp)
4. Resting Blood Pressure (trestbps)
5. Serum Cholesterol (chol)
6. Fasting Blood Sugar (fbs)
7. Resting ECG (restecg)
8. Maximum Heart Rate (thalach)
9. Exercise-Induced Angina (exang)
10. ST Depression (oldpeak)
11. Slope
12. Number of Major Vessels (ca)
13. Thalassemia (thal)

## Data Preprocessing

The following preprocessing steps were performed:

- Missing numerical values were handled using median imputation.
- Missing categorical values were handled using most-frequent imputation.
- Categorical features were converted using One-Hot Encoding.
- Numerical features were scaled using StandardScaler.
- The dataset was divided into training and testing sets using an 80:20 stratified split with `random_state=42`.

## Machine Learning Models

Five classical machine learning algorithms were trained and compared:

1. Logistic Regression
2. K-Nearest Neighbors (KNN) – k = 5
3. Decision Tree
4. Random Forest – 200 trees
5. Support Vector Machine (SVM)

## Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score
- 5-Fold Stratified Cross-Validation

### Model Comparison Results

| Model | Accuracy | ROC-AUC |
|---|---:|---:|
| Logistic Regression | 88.52% | 0.9665 |
| SVM | 88.52% | 0.9643 |
| KNN | 88.52% | 0.9529 |
| Random Forest | 85.25% | 0.9432 |
| Decision Tree | 73.77% | 0.7440 |

**Best Performing Model:** Logistic Regression achieved the highest test ROC-AUC score of 0.9665 and the highest mean 5-fold cross-validation ROC-AUC of 0.9025.

## Logistic Regression Results

At the default classification threshold of 0.50:

| Metric | Score |
|---|---:|
| Accuracy | 88.52% |
| Precision | 83.87% |
| Recall | 92.86% |
| F1-Score | 88.14% |

### Threshold Optimization

An additional threshold optimization experiment was performed using a separate validation split from the training data.

The selected threshold was **0.6736**.

Test-set results at this threshold:

- Accuracy: 91.80%
- F1-Score: 90.91%

These results are exploratory and have not been clinically validated.

## Feature Importance

Feature importance was analysed to understand which clinical attributes influenced model predictions.

The analysis used:

- Logistic Regression coefficients
- Decision Tree feature importance
- Random Forest feature importance

This helps provide insight into the factors influencing the model's predictions.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- Jupyter Notebook

## Project Structure

```text
heart-disease-prediction/
│
├── heart_disease_prediction.ipynb
├── processed.cleveland.data
├── README.md
└── requirements.txt
```

## How to Run the Project

### Step 1: Clone the Repository

```bash
git clone <your-github-repository-url>
```

### Step 2: Open the Project Folder

```bash
cd heart-disease-prediction
```

### Step 3: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 4: Open the Notebook

```bash
jupyter notebook heart_disease_prediction.ipynb
```

You can also upload the notebook and dataset to Google Colab.

**Important:** Keep `processed.cleveland.data` in the same working directory as the notebook before running the cells.

## Limitations

- The dataset contains only 303 records.
- The project uses only the Cleveland subset.
- Possible sampling bias may affect model performance.
- No external clinical validation has been performed.
- The model predicts existing dataset labels, not future disease development.

## Future Scope

- Evaluate the models using larger and more diverse datasets.
- Perform external validation.
- Apply more systematic hyperparameter tuning.
- Develop a simple web interface for demonstration after appropriate validation.

## Acknowledgement

We acknowledge the UCI Machine Learning Repository for providing the Cleveland Heart Disease dataset used in this project.

---
