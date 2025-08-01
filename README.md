# 🧠 Demand Forecasting & Inventory Optimization with Machine Learning

This project forecasts weekly product demand and optimizes inventory using **Prophet** and **XGBoost** — built on real-world Walmart sales data.

---

## 📊 Problem Statement

Businesses face costly inventory decisions due to unpredictable demand.  
This project forecasts demand and calculates optimal **Reorder Point (ROP)** and **Safety Stock** to minimize both **stockouts** and **holding costs**.

---

## 🛠️ Technologies Used

- Python (Pandas, NumPy, Matplotlib, Seaborn)
- Facebook Prophet (Time Series Forecasting)
- XGBoost (Supervised ML)
- Scikit-learn (Evaluation)
- Inventory Theory (ROP, Safety Stock)

---

## 📁 Dataset

- `train.csv`: Weekly sales per store & department  
- `features.csv`: CPI, Fuel Price, Unemployment, IsHoliday  
- `stores.csv`: Store metadata (type, size)

---

## 🔁 Methods & Workflow

1. **Data Preprocessing**
   - Merged all datasets
   - Filtered one store and department
   - Engineered features like Week, Month, DayOfWeek

2. **Forecasting Models**
   - 📈 Prophet: time series model for weekly sales
   - 🌲 XGBoost: regression model using CPI, holidays, etc.

3. **Inventory Optimization**
   - Calculated **average demand**, **standard deviation**
   - Computed **Safety Stock** and **Reorder Point (ROP)**
   - Simulated **holding and stockout costs**

---

## 📉 Results

| Metric             | Value        |
|--------------------|--------------|
| Avg Weekly Demand  | ₹28,130.73   |
| Std Deviation      | ₹10,024.39   |
| Safety Stock       | ₹23,318.47   |
| ROP (Reorder Point)| ₹79,579.93   |
| XGBoost MAE        | ₹18,124.38   |
| XGBoost RMSE       | ₹356M (very large due to scale) |

---

## 📌 Key Takeaways

- 📦 Designed a real-world inventory control model
- 📊 Compared statistical vs ML-based forecasting
- 🔍 Learned practical ML deployment for supply chain

---

## 📁 Files in This Repo

- `/notebooks/demand_forecasting_final.ipynb`: Main notebook
- `/data/`: Contains train, features, and store datasets
- `/report/`: Optional summary/report

---

## 📬 Author

**Saurabh Shukla**  
📧 saurabhshukla30910@gmai 
🔗 [LinkedIn Profile](https://www.linkedin.com/in/your-profile/)  
🔗 [Portfolio / Blog](https://your-portfolio-link.com)

---

## ⭐ If you like it...

Leave a ⭐️ or connect with me on LinkedIn. I’m open to collaboration and roles in **data science, analytics, and supply chain optimization**!

