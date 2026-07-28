#  Student Lifestyle & Academic Performance Analysis

A data science project that analyzes the relationship between students' lifestyle habits and academic performance using data preprocessing, visualization, classification, and clustering techniques.

---

##  Overview

This project explores how factors such as **sleep duration, stress levels, coffee consumption, academic year, and major** influence student GPA. Using a simulated student dataset, the project applies the complete data science workflow—from data cleaning and preprocessing to machine learning and clustering—to uncover meaningful patterns and predict academic performance.

Developed as part of the **Foundations of Data Science (FDS)** course, the project demonstrates essential concepts in data preprocessing, exploratory data analysis (EDA), feature engineering, supervised learning, and unsupervised learning.

---

##  Features

- Data cleaning and missing value handling
- Exploratory Data Analysis (EDA)
- Data visualization using histograms, scatter plots, and KDE plots
- Feature encoding using Label Encoding and One-Hot Encoding
- Feature scaling using StandardScaler
- GPA categorization into performance levels
- Random Forest classification model
- K-Means clustering for student segmentation
- Model evaluation using classification metrics and confusion matrix

---

##  Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

##  Dataset Features

The dataset contains student-related attributes including:

- Sleep Hours
- Stress Level
- Academic Year
- Coffee Consumption
- Major
- Sleep Issues
- Use of Sleep Technology
- GPA

---

##  Project Workflow

### 1. Data Loading
- Load the student lifestyle dataset
- Explore dataset structure and missing values

### 2. Data Preprocessing
- Handle missing values using mean imputation
- Encode categorical variables
- Scale numerical features
- Prepare data for machine learning

### 3. Exploratory Data Analysis
Visualizations include:
- GPA Distribution
- GPA vs Sleep Hours
- GPA vs Coffee Consumption
- Kernel Density Estimation (KDE)
- Histograms

### 4. Feature Engineering
- Convert GPA into three categories:
  - Low
  - Medium
  - High

### 5. Machine Learning
Train a **Random Forest Classifier** to predict GPA categories.

### 6. Model Evaluation
Evaluate performance using:
- Classification Report
- Confusion Matrix

### 7. Clustering
Use **K-Means Clustering** to group students with similar lifestyle and academic characteristics.

---

##  Machine Learning Techniques

### Supervised Learning
- Random Forest Classification

### Unsupervised Learning
- K-Means Clustering

---

##  Visualizations

The notebook includes:

- Histogram of GPA
- KDE Plot
- GPA vs Sleep Hours
- GPA vs Coffee Consumption
- Cluster Visualization
- Confusion Matrix

---

##  Installation

Clone the repository

```bash
git clone https://github.com/yourusername/FDS-project.git
```

Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```
FDS Project.ipynb
```

---

##  Learning Outcomes

This project demonstrates:

- Data preprocessing
- Missing value handling
- Feature engineering
- Data visualization
- Classification using Random Forest
- Unsupervised learning with K-Means
- Model evaluation
- End-to-end data science workflow

---

##  Future Improvements

- Train additional machine learning models such as Logistic Regression, Decision Trees, and XGBoost for comparison.
- Perform hyperparameter tuning to improve model performance.
- Use feature importance analysis to identify the strongest predictors of academic performance.
- Build an interactive dashboard using Streamlit or Flask.
- Apply the workflow to a real-world student dataset for improved insights.

