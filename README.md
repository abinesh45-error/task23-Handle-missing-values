# Task 23 – Handling Missing Values Using Python Pandas

## 📌 Project Overview

This project focuses on identifying and handling missing values in a real-world student performance dataset using Python Pandas.

The main objective is to understand missing data, choose suitable techniques to handle it, and compare the dataset before and after cleaning.

## 🎯 Objectives

- Load a public dataset using Pandas.
- Identify missing values in every column.
- Count missing values before cleaning.
- Handle missing values using suitable techniques.
- Understand mean, median, mode and forward fill.
- Compare missing values before and after cleaning.
- Display before-and-after datasets.
- Understand when filling missing values can produce incorrect results.

## 📂 Dataset Details

- **Dataset Name:** Student Performance Factors
- **Source:** Kaggle
- **Dataset Link:** https://www.kaggle.com/datasets/lainguyn123/student-performance-factors
- **Tool Used:** Python Pandas in Google Colab
- **Format:** CSV

## 🛠️ Tools and Technologies

- Python 3
- Google Colab
- Pandas
- NumPy
- CSV Dataset

## 📖 Data Cleaning Process

### 1. Dataset Import

Imported the public student performance dataset into Google Colab using Pandas.

### 2. Identify Missing Values

Used the following functions:

```python
df.isnull().sum()
df.isnull().sum().sum()
```

Identified missing values in every column.

### 3. Handle Missing Values

Selected suitable methods based on column types and meaning.

- Mean: For suitable numerical columns.
- Median: For numerical columns with outliers or skewed distributions.
- Mode: For categorical columns.
- Fixed value: For appropriate unknown or unavailable categories.
- Remove rows: When missing information makes a record unusable.
- Leave and flag: When the missing information should remain unknown.

Each decision is documented with a reason.

### 4. Before and After Comparison

Compared the original dataset with the cleaned dataset.

| Metric | Before | After |
|---|---|---|
| Total Rows | [Enter count] | [Enter count] |
| Total Columns | 20 | 20 |
| Missing Values | [Enter count] | [Enter count] |

### 5. Missing Value Comparison

Displayed the missing value count for every column before and after cleaning.

### 6. Special Observation

Filling missing values can sometimes produce incorrect results.

For example, replacing a missing student attendance percentage with the mean attendance may create a misleading value because the student's actual attendance is unknown.

## 📊 Results and Observations

- Identified missing values across dataset columns.
- Applied suitable missing-value handling techniques.
- Compared missing-value counts before and after cleaning.
- Checked the cleaned dataset using Pandas.
- Documented the reasons behind cleaning decisions.

## 📸 Before and After Evidence

Screenshots included:

1. Original dataset using `df.head()`.
2. Missing value count before cleaning.
3. Missing value handling operations.
4. Cleaned dataset using `df.head()`.
5. Missing value count after cleaning.
6. Before-and-after comparison.

## 📁 Project Structure

```text
Task-23-Handling-Missing-Values/
│
├── student_performance.csv
├── Missing_Values_Analysis.ipynb
├── cleaned_student_performance.csv
├── README.md
│
└── Screenshots/
    ├── Before_Cleaning.png
    ├── Missing_Count_Before.png
    ├── After_Cleaning.png
    └── Missing_Count_After.png
```

## 🚀 How to Run

1. Clone or download this repository.
2. Open the notebook in Google Colab.
3. Upload the original CSV dataset.
4. Run all notebook cells.
5. Review missing-value counts before and after cleaning.
6. Download the cleaned CSV file.

## 👨‍💻 Author

**Abinesh T S**

B.Tech – Artificial Intelligence and Data Science

## 📌 Conclusion

This project helped me understand how to identify and handle missing values using Python Pandas. I learned how to select suitable data-cleaning techniques and maintain data quality through before-and-after comparisons.
