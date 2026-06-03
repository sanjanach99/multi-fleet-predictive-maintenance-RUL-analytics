# 📊 Multi-Fleet Predictive Maintenance & RUL Analytics

An end-to-end Machine Learning and Business Intelligence framework designed to track equipment health, analyze drift patterns, and predict the **Remaining Useful Life (RUL)** of multi-fleet industrial assets using the NASA Turbofan Engine Dataset.

---

## 🌐 Live Interactive Dashboard
Aap is project ka fully operational aur live control center yahan check kar sakte hain:
👉 **[Click Here to View Live Tableau Dashboard](https://public.tableau.com/views/Multi-FleetPredictiveMaintenanceRULAnalytics/Dashboard1)**

---

## 📁 Repository Structure & Notebook Progression

Project pipeline ko baseline data analysis se lekar large-scale deployment optimization tak completely design kiya gaya hai:

* **`dashboards/`**: Contains Tableau layout assets and visual metadata.
* **`data/`**: Processed data payloads (`nasa_predictive_maintenance_inference.csv`) used to drive the active dashboard charts.
* **`notebooks/`**: 
  * `01_Data_Understanding.ipynb`: Initial Exploratory Data Analysis (EDA) and sensor distribution modeling.
  * `02_PySpark_FD001_Analysis.ipynb`: Scaled time-series pipeline using PySpark DataFrames for distributed data chunks.
  * `03_MultiFleet_Analysis.ipynb`: Multi-fleet generalized data profiling and overlapping degradation mapping.
  * `04_MultiFleet_Model_Improvement.ipynb`: Model fine-tuning, error optimization loops, and final production RUL arrays.

---

## 🛠️ Tech Stack Used
* **Data & Big Data Analytics:** Python, PySpark, Pandas, NumPy, Scikit-Learn
* **Business Intelligence:** Tableau Public
* **Version Control:** GitHub
