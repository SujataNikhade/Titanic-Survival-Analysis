# 🚢 Titanic Survival Analysis (EDA)
📌 Project Overview

This project performs Exploratory Data Analysis (EDA) on the famous Titanic dataset to understand the factors that influenced passenger survival.
The analysis focuses on data cleaning, statistical analysis, visualization, and insight generation using Python.

# #📂 Dataset Information

Rows: 891

Columns: 12 (reduced to 9 after preprocessing)

Target Variable: Survived

0 → Did not survive

1 → Survived

## 🧹 Data Cleaning & Preprocessing

Checked dataset shape, data types, and missing values

Removed unnecessary columns:

PassengerId, Name, Ticket

Handled missing values:

Age → filled with median

Embarked → filled with mode (S)

Verified no duplicate rows

Cabin values were forward/backward filled for completeness (not heavily used in analysis)

## 📊 Exploratory Data Analysis
### 🔹 Survival Distribution

38.3% passengers survived

61.6% passengers did not survive

### 🔹 Gender-based Survival

Female passengers had a higher survival rate than male passengers

Gender played a significant role in survival outcomes

### 🔹 Passenger Class & Survival

Survival rate varied significantly across passenger classes:

First Class: ~63%

Second Class: ~47%

Third Class: ~24%

➡ Indicates strong association between socio-economic status and survival

### 🔹 Age Analysis

Age distribution analyzed using:

Histogram

Boxplot

QQ plot

Missing ages filled using median

Age did not show a strong impact on survival

### 🔹 Fare Analysis

Fare distribution was right-skewed

Log transformation made it closer to a normal distribution

Higher fares were strongly associated with higher survival probability

## 📈 Statistical Techniques Used

Empirical Rule (68–95–99.7)

Chebyshev’s Inequality

Central Limit Theorem (CLT) simulation

Normality checks using QQ plots

## 📌 Key Insights

Passenger class and fare were major factors influencing survival

Gender significantly impacted survival chances

Age had limited influence compared to fare and class

First-class passengers likely had better access to lifeboats

## 🛠 Tools & Libraries

Python

Pandas

NumPy

Matplotlib

Seaborn

SciPy


## 🚀 Conclusion

This analysis demonstrates how data cleaning, visualization, and statistics can be combined to extract meaningful insights from real-world data.
The project serves as a strong beginner-to-intermediate level EDA portfolio project.
