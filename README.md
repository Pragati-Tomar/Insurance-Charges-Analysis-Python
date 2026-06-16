# 📊 Insurance Charges Analysis and Feature Engineering

> **Exploratory Data Analysis and Feature Engineering on Medical Insurance Data to Understand Factors Influencing Insurance Charges**

---

## 📑 Table of Contents

* [Brief Summary](#-brief-summary)
* [Overview](#-overview)
* [Problem Statement](#-problem-statement)
* [Dataset](#-dataset)
* [Tools and Technologies](#-tools-and-technologies)
* [Methods](#-methods)

  * [Data Cleaning](#data-cleaning)
  * [Exploratory Data Analysis (EDA)](#exploratory-data-analysis-eda)
  * [Feature Engineering](#feature-engineering)
  * [Data Preprocessing](#data-preprocessing)
  * [Feature Selection](#feature-selection)

    * [Pearson Correlation](#pearson-correlation)
    * [Chi-Square Test](#chi-square-test)
* [Key Insights](#-key-insights)
* [Dashboard / Model / Output](#-dashboard--model--output)
* [How to Run the Project](#-how-to-run-the-project)
* [Results & Conclusion](#-results--conclusion)
* [Future Work](#-future-work)
* [Author & Contact](#-author--contact)

---

## 📝 Brief Summary

This project performs **Exploratory Data Analysis (EDA)** and **feature engineering** on a medical insurance dataset to identify the key factors that influence insurance charges and prepare the data for predictive modeling.

---

## 📖 Overview

The project analyzes an insurance dataset containing demographic and health-related information of individuals. It focuses on data cleaning, visualization, preprocessing, and statistical feature selection techniques to uncover meaningful patterns affecting medical insurance costs.

---

## ❓ Problem Statement

Medical insurance charges vary significantly depending on factors such as **age**, **BMI**, **smoking habits**, and **region**. The goal is to understand these relationships through statistical analysis and feature engineering, enabling better predictive modeling in the future.

---

## 📂 Dataset

| Attribute                  | Value                     |
| -------------------------- | ------------------------- |
| **Source**                 | Insurance Charges Dataset |
| **Number of Observations** | 1,338                     |
| **Number of Features**     | 7                         |
| **Target Variable**        | Charges                   |

### Features

* Age
* Sex
* BMI
* Children
* Smoker
* Region
* Charges

---

## 🛠️ Tools and Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* SciPy
* Scikit-learn
* Jupyter Notebook

---

## 🔍 Methods

### Data Cleaning

* Checked for missing values.
* Removed duplicate records.

### Exploratory Data Analysis (EDA)

* Distribution analysis using histograms.
* Count plots for categorical variables.
* Boxplots for outlier detection.
* Correlation heatmap for numerical features.

### Feature Engineering

* Applied label encoding to categorical variables.
* Performed one-hot encoding for the `Region` feature.
* Created BMI categories:

  * Underweight
  * Normal
  * Overweight
  * Obese

### Data Preprocessing

* Standardized numerical features using `StandardScaler`.

### Feature Selection

#### Pearson Correlation

Used Pearson Correlation to measure the strength of relationships between numerical variables and insurance charges.

#### Chi-Square Test

Applied the Chi-Square statistical test to evaluate the significance of categorical features.

---

## 💡 Key Insights

* 🚬 **Smoking status** has the strongest influence on insurance charges.
* 👤 **Age** is positively correlated with higher charges.
* ⚖️ **Obesity** contributes significantly to increased medical expenses.
* 🌍 **Regional differences** have comparatively smaller effects.
* 🧠 **Feature engineering** improves dataset quality and interpretability.

---

## 📈 Dashboard / Model / Output

The analysis generated the following visualizations:

* 📊 Histograms
* 📉 Count Plots
* 📦 Boxplots
* 🔥 Correlation Heatmap
* 📐 Pearson Correlation Analysis
* 📋 Chi-Square Feature Significance Analysis

### Final Selected Features

* Age
* Gender
* BMI
* Number of Children
* Smoking Status
* Southeast Region
* Obese BMI Category

---

## 🚀 How to Run the Project

### 1. Clone the Repository

```bash
git clone <repository-link>
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook:

```text
notebooks/insurance_analysis.ipynb
```

---

## ✅ Results & Conclusion

The analysis demonstrates that **smoking status**, **age**, and **obesity** are the most influential factors affecting medical insurance charges. Statistical techniques such as **Pearson Correlation** and the **Chi-Square Test** effectively identify meaningful features, improving the dataset's suitability for future predictive modeling.

---

## 🔮 Future Work

* Build regression models for insurance charge prediction.
* Compare multiple machine learning algorithms.
* Perform hyperparameter tuning.
* Deploy the model using **Streamlit** or **Flask**.
* Develop an interactive analytics dashboard.

---

## 👩‍💻 Author & Contact

### **Pragati Tomar**

* 📧 **Email:** [officialpragatitomar@gmail.com](mailto:officialpragatitomar@gmail.com)
* 💼 **LinkedIn:** https://www.linkedin.com/in/pragatitomar10
* 🐙 **GitHub:** https://github.com/Pragati-Tomar