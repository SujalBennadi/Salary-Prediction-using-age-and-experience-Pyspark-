# 💼 Salary Prediction using Linear Regression (PySpark)

## 📘 Project Overview
This project predicts employee salaries based on their **Age** and **Experience** using **PySpark’s Machine Learning (MLlib)** library.  
The goal is to demonstrate how distributed machine learning can be applied to real-world regression problems efficiently using Spark.

---

## 🧠 Objectives
- Load and preprocess employee data
- Combine multiple features (`Age`, `Experience`) into a single feature vector
- Train a **Linear Regression** model to predict `Salary`
- Evaluate model performance using metrics like RMSE and R²

---

## ⚙️ Technologies Used
- **Language:** Python  
- **Framework:** Apache Spark (PySpark)  
- **Libraries:** pyspark.ml (for ML pipeline)  
- **Environment:** Jupyter Notebook / Databricks  

---

## 🧩 Dataset Description
The dataset contains the following columns:

| Column Name | Description |
|--------------|-------------|
| **Name** | Employee name |
| **Age** | Age of the employee |
| **Experience** | Total years of work experience |
| **Salary** | Current salary (target variable) |

Example data:
| Name | Age | Experience | Salary |
|------|-----|-------------|--------|
| John | 25  | 2           | 30000  |
| Emma | 30  | 5           | 45000  |
| Raj  | 35  | 8           | 60000  |

---

## 🧮 Steps in the Notebook

### 1️⃣ Import Required Libraries
```python
from pyspark.sql import SparkSession
from pyspark.ml.feature import VectorAssembler
from pyspark.ml.regression import LinearRegression


