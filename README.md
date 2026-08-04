# Employee Attrition Prediction

A machine learning project that predicts whether an employee is likely to leave a company using the IBM HR Analytics Employee Attrition dataset. The project compares multiple classification models and evaluates their performance.

## Dataset

- **Source:** https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset
- **Samples:** 1,470 employees
- **Features:** 35 HR-related features
- **Target:** Attrition (Yes/No)


Run the notebooks in the following order:

1. `01_pra.ipynb`
2. `02_data_cleaning.ipynb`
3. `03_model_building.ipynb`

## Models

- Logistic Regression
- Support Vector Machine (SVM)
- Decision Tree
- Random Forest
- Tuned Random Forest
- K-Nearest Neighbors (KNN)
- Naive Bayes
- Gradient Boosting

## Results

| Model | Accuracy | F1 Score |
| :---- | -------: | -------: |
| **Logistic Regression** | **0.8707** | **0.5000** |
| SVM | 0.8231 | 0.4902 |
| Decision Tree | 0.8333 | 0.4096 |
| Naive Bayes | 0.6463 | 0.3953 |
| Gradient Boosting | 0.8639 | 0.3750 |
| KNN | 0.8503 | 0.3125 |
| Tuned Random Forest | 0.8231 | 0.2571 |
| Random Forest | 0.8333 | 0.1967 |

Logistic Regression achieved the best overall performance on this dataset, while Naive Bayes achieved the highest recall, making it useful when minimizing missed attrition cases is important.

## Key Findings

- Overtime was one of the strongest indicators of employee attrition.
- Employees with lower job satisfaction and work-life balance were more likely to leave.
- Business travel and job role also influenced attrition.
- Since the dataset is imbalanced, F1 score was used as the primary evaluation metric instead of accuracy.

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Getting Started

Install the required packages:

```bash
pip install -r requirements.txt
```

Then run the notebooks in order:

```text
01_pra.ipynb
      ↓
02_data_cleaning.ipynb
      ↓
03_model_building.ipynb
```
