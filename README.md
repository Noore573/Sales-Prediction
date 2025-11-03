# 💼 Sales Prediction using Python

## 📘 Project Overview
This project applies **machine learning regression** techniques to predict **sales revenue** based on **advertising spending** across multiple media channels — **TV**, **Radio**, and **Newspaper**.  

The goal is to analyze how different types of advertising influence sales performance and to build an accurate predictive model that can guide **marketing strategy and budget allocation**.

---

## 🎯 Objectives
- Explore and visualize relationships between advertising spend and sales.  
- Preprocess and prepare data for modeling.  
- Train multiple regression models to predict future sales.  
- Evaluate and compare model performance using key metrics.  
- Derive actionable business insights from the results.

---

## 📂 Dataset
**Dataset Name:** Advertising and Sales Dataset  
**Source:** [Kaggle - Advertising Dataset](https://www.kaggle.com/datasets/yyour-link-here) *(or UCI Machine Learning Repository)*  

### Features:
| Feature | Description |
|----------|-------------|
| `TV` | Advertising budget spent on TV (in thousands) |
| `Radio` | Advertising budget spent on radio (in thousands) |
| `Newspaper` | Advertising budget spent on newspaper (in thousands) |
| `Sales` | Product sales (in thousands of units, target variable) |

---

## 🧠 Methodology

### 1️⃣ Data Exploration
- No missing values or duplicates detected.  
- Visualized feature distributions and relationships.  
- Found that **TV** and **Radio** have strong correlations with **Sales**, while **Newspaper** has weak correlation.

### 2️⃣ Data Preprocessing
- Removed unnecessary columns (`Unnamed: 0`).  
- Verified datatypes and scaled features using **StandardScaler**.  
- Split dataset into **80% training** and **20% testing** subsets.  

### 3️⃣ Model Building
Trained and evaluated three regression models:
- **Linear Regression**
- **Decision Tree Regressor**
- **Random Forest Regressor**

### 4️⃣ Evaluation Metrics
Each model was evaluated using:
- **R² (Coefficient of Determination)**
- **MAE (Mean Absolute Error)**
- **RMSE (Root Mean Squared Error)**

---

## 📊 Results

| Model | R² | MAE | RMSE |
|--------|-----|------|------|
| **Linear Regression** | 0.899 | 1.461 | 1.782 |
| **Decision Tree** | 0.931 | 0.985 | 1.475 |
| **Random Forest** | **0.981** | **0.621** | **0.769** |

✅ **Best Model:** Random Forest Regressor  
The Random Forest model achieved **98% accuracy**, indicating it captures both linear and nonlinear dependencies between ad spend and sales exceptionally well.

---

## 🌟 Feature Importance (from Random Forest)
| Feature | Importance |
|----------|-------------|
| **TV** | Highest |
| **Radio** | Moderate |
| **Newspaper** | Minimal |

📈 **Interpretation:**
- **TV advertising** is the **most influential** factor driving sales.  
- **Radio** contributes positively but less significantly.  
- **Newspaper** ads have a **negligible impact** on sales — indicating low ROI from print media.

---

## 💡 Business Insights
1. **Optimize Ad Budgets:**  
   Allocate more budget toward **TV** and **Radio** for maximum sales impact.  
   Reduce **Newspaper** spending, as it adds little to sales growth.  

2. **Predictive Marketing:**  
   The Random Forest model enables businesses to **forecast sales** based on planned ad investments before campaigns are launched.  

3. **Data-Driven Decision-Making:**  
   Marketing teams can use this model to simulate *what-if* scenarios — e.g., "What happens if we increase TV ad spend by 10%?"

4. **ROI Improvement:**  
   Shifting focus from print to broadcast and digital platforms can significantly improve **return on advertising investment**.

---

## 🛠️ Technologies Used
- **Python** 🐍  
- **Pandas**, **NumPy** — Data cleaning and manipulation  
- **Matplotlib**, **Seaborn** — Data visualization and trend analysis  
- **Scikit-learn** — Machine learning models and metrics  

---