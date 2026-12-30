# Smart Outcome Predictor
## Project Overview

The **Smart Outcome Predictor** is a machine learning project developed to predict students' **course completion status** and **final scores** using ensemble learning techniques. The project applies multiple ensemble algorithms to improve prediction accuracy and compares their performance using standard evaluation metrics.

---

## Objectives

- Predict whether a student will complete a course.
- Predict the student's final course score.
- Compare different ensemble learning techniques.
- Identify the best-performing classification and regression models.

---

## Dataset

**Dataset Name:**

`Smart_Outcome_Predictor_Dataset_5200.xlsx`

### Target Variables

- **completion_status** (Classification)
- **final_score** (Regression)

### Features

- student_id
- age
- country_region
- device_type
- education_background
- course_level
- course_category
- course_start_date
- week_of_year
- sessions
- time_spent_hours
- videos_watched
- quiz_attempts
- assignments_submitted
- forum_posts
- avg_quiz_score
- attendance_rate

---

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- LightGBM

---

## Ensemble Learning Models

### Classification

- Bagging Classifier
- AdaBoost Classifier
- Gradient Boosting Classifier
- LightGBM Classifier
- XGBoost Classifier
- Voting Classifier
- Stacking Classifier

### Regression

- Bagging Regressor
- AdaBoost Regressor
- Gradient Boosting Regressor
- LightGBM Regressor
- XGBoost Regressor
- Stacking Regressor

---

## Data Preprocessing

The following preprocessing steps were performed:

- Loaded the dataset
- Checked missing values
- Removed duplicate records
- Converted course_start_date into numerical features
- Encoded categorical variables using LabelEncoder
- Filled missing values using SimpleImputer
- Applied feature scaling using StandardScaler
- Split the dataset into training and testing sets

---

## Evaluation Metrics

### Classification

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

### Regression

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

---

## Project Structure

```
Smart_Outcome_Predictor/
│
├── Smart_Outcome_Predictor.ipynb
├── Smart_Outcome_Predictor_Dataset_5200.xlsx
├── README.md
├── requirements.txt
├── Classification_Results.csv
├── Regression_Results.csv
├── Best_Model.pkl
├── Images/
│   ├── Accuracy_Comparison.png
│   ├── Regression_Comparison.png
│   ├── Confusion_Matrix.png
│   ├── Correlation_Heatmap.png
│   └── Feature_Importance.png
└── Project_Report.pdf
```

---

## How to Run

1. Open the notebook in Google Colab.
2. Upload the dataset `Smart_Outcome_Predictor_Dataset_5200.xlsx`.
3. Install the required libraries if needed.
4. Run all notebook cells in sequence.
5. Review the evaluation metrics, comparison tables, and graphs.

---

## Results

The project successfully compares multiple ensemble learning techniques for both classification and regression tasks. The models are evaluated using standard performance metrics, and the best-performing models are selected based on their prediction accuracy and overall performance.

---

