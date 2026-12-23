<h1 align="center">📉 Customer Churn Analytics Dashboard</h1>
 
<h3 align="center">
Churn Analysis and Prediction using Python, Random Forest and Power BI
</h3>
 
<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Python-EDA-3776AB?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Scikit--learn-Random%20Forest-F7931E?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Project-Completed-brightgreen?style=for-the-badge" />
</p>
 
## 📖 Project Overview
 
This project analyzes why customers leave a telecom service, using a dataset of **6,418 customers and 32 columns**.
 
It combines exploratory analysis in Python, a **Random Forest** model that predicts churn, and an interactive Power BI dashboard.
 
---
 
# 📑 Table of Contents
 
- [Project Highlights](#-project-highlights)
- [Tech Stack](#-tech-stack)
- [Dashboard Features](#-dashboard-features)
- [KPIs Used](#-kpis-used)
- [Dashboard Screenshots](#-dashboard-screenshots)
- [Project Structure](#-project-structure)
- [Exploratory Data Analysis](#-exploratory-data-analysis)
- [Predictive Model](#-predictive-model)
- [Key Insights](#-key-insights)
- [How to Use](#-how-to-use)
- [Connect With Me](#-connect-with-me)
 
---
 
# ✨ Project Highlights
 
✔ Exploratory Data Analysis in Python
 
✔ Random Forest Churn Prediction
 
✔ Interactive Power BI Dashboard
 
✔ Demographic, Geographic, Account and Service Views
 
---
 
# 🛠 Tech Stack
 
| Technology | Purpose |
|------------|---------|
| Python (Pandas, NumPy) | Data Preparation |
| Matplotlib & Seaborn | Charts |
| Scikit-learn | Machine Learning |
| Microsoft Power BI | Dashboard Development |
| Git & GitHub | Version Control |
 
---
 
# 📊 Dashboard Features
 
- Churn by Gender and Age Group
- Churn Rate by State
- Churn Rate by Payment Method, Contract and Tenure
- Churn Rate by Internet Type and Services Used
- Churn by Category
- Married and Monthly Charge Range Filters
 
---
 
# 📈 KPIs Used
 
| KPI | Value |
|-----|-------|
| Total Customers | 6,418 |
| New Joiners | 411 |
| Total Churn | 1,732 |
| Churn Rate | 27.0% |
 
---
 
# 📸 Dashboard Screenshots
 
<p align="center">
<img src="https://github.com/ImTaRunGupTa/Customer_Chrun_Analytics/blob/main/Churn%20Analytics%20Dashboard.png" width="95%">
</p>
 
---
 
# 📁 Project Structure
 
```text
Customer_Chrun_Analytics
│
├── customer_churn_dataset.csv
├── Churn_EDA.ipynb
├── churn_predictive_model.ipynb
├── Churn_Analytics_Dashboard.pbix
├── Churn_Analytics_Dashboard.png
└── README.md
```
 
---
 
# 🔍 Exploratory Data Analysis
 
- Customer status, churn categories and churn reasons
- Churn by gender, age and marital status
- Monthly charge, revenue, tenure and refunds by customer status
- Churn by contract, payment method and internet type
- Correlation heatmap
 
---
 
# 🤖 Predictive Model
 
A Random Forest classifier (200 trees, balanced class weights) predicts whether a customer will stay or churn. New joiners are excluded, and 20% of the data is held out for testing.
 
| Metric | Test Score |
|--------|-----------|
| Accuracy | 84.11% |
| Precision (Churned) | 72.16% |
| Recall (Churned) | 73.20% |
| F1 Score (Churned) | 72.68% |
| ROC-AUC | 0.89 |
 
---
 
# 🎯 Key Insights
 
- 📝 Month-to-month customers churned at **46.5%**, against 11.0% for one-year and 2.7% for two-year contracts.
- 🌐 Fiber Optic users churned at **41.1%**, against 25.7% for Cable and 19.4% for DSL.
- 🏁 Competitor was the largest churn category, with 761 of 1,732 churned customers.
- 🗺️ Jammu & Kashmir had the highest churn rate at 57.2%.
 
---
 
# 🚀 How to Use
 
```bash
git clone https://github.com/ImTaRunGupTa/Customer_Chrun_Analytics.git
```
 
1. Open `Churn_Analytics_Dashboard.pbix` in **Microsoft Power BI Desktop** and use the filters.
2. Open the notebooks in **Jupyter** or **Google Colab**.
3. Update the dataset path in each notebook. `Churn_EDA.ipynb` reads `customer_churn_data.csv`, so change it to `customer_churn_dataset.csv`.
 
---
 
# 🌐 Connect With Me
 
<p align="center">
 
<a href="https://github.com/ImTaRunGupTa">
<img src="https://img.shields.io/badge/GitHub-ImTaRunGupTa-181717?style=for-the-badge&logo=github">
</a>
 
<a href="https://www.linkedin.com/in/tarungupta190504/">
<img src="https://img.shields.io/badge/LinkedIn-Tarun%20Gupta-0077B5?style=for-the-badge&logo=linkedin">
</a>
 
</p>
 
