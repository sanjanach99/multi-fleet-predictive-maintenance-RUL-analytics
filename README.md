# 📊 Multi-Fleet Predictive Maintenance & RUL Analytics

An end-to-end Big Data Engineering and Decision Science framework designed to ingest high-frequency industrial time-series sensor streams, scale transformation pipelines, and predict the **Remaining Useful Life (RUL)** of multi-fleet turbofan assets using the NASA Turbofan Engine Dataset. 

This project bridges the gap between raw telemetry data pipeline orchestration and real-time operational decision-making.

---

## 🌐 Live Interactive Dashboard
You can explore the fully operational, live executive control center here:
👉 **[Click Here to View Live Interactive Dashboard](https://public.tableau.com/views/Multi-FleetPredictiveMaintenanceRULAnalytics/Dashboard1)**

---

## 💡 Project Overview: What is this project about?
Unscheduled downtime in heavy industrial operations costs companies millions of dollars annually. This framework leverages historical sensor arrays to build a scalable system that flags equipment degradation and estimates failure horizons long before a breakdown occurs. 

The architecture is divided into two core functional paradigms:
1. **The Data Engineering Pipeline:** Handling high-volume time-series telemetry streams across multiple distinct fleets and scaling heavy feature transformation workflows.
2. **The Data Analytics & BI Layer:** Synthesizing continuous regression outputs into discrete operational risk tiers (*Critical, Warning, Healthy*) and building interactive visual control rooms for maintenance engineering teams.

---

## 🛠️ Technical Deep Dive: Workflow Breakdown

### ⚙️ 1. Data Engineering Core (Ingestion, Scaling & Processing)
* **Distributed Big Data Processing:** Leveraged **PySpark DataFrames** to handle massive time-series streaming simulation matrices, ensuring the preprocessing pipeline scales efficiently across multi-fleet log architectures.
* **Feature Engineering & Transformation:** Implemented time-series rolling windows, cumulative cycle tracking, and sensor noise smoothing filters to isolate clear asset degradation trajectories.
* **Supervised Target Formulation:** Synthesized dynamic RUL (Remaining Useful Life) target labels per asset by mapping degradation ceilings against operating lifecycles, turning raw sensor streams into ML-ready inputs.
* **Optimized Production Payload:** Structured a clean, lightweight downstream inference payload (`nasa_predictive_maintenance_inference.csv`) optimized specifically for millisecond dashboard loading times.

### 📈 2. Data Analytics & Decision Science (BI, Metrics & Domain Trends)
* **Operational Risk Stratification:** Translated continuous predictive RUL parameters into discrete, high-impact business thresholds:
  * 🔴 **Critical:** Assets operating below safety cycle buffers (Immediate overhaul required).
  * 🟡 **Warning:** Declining operational margins (Schedule targeted inspection).
  * 🟢 **Healthy:** Stable baseline performance profiles.
* **Model Variance & Drift Tracking:** Designed fleet-wide scatter distributions comparing *Predicted vs. Actual RUL* curves to monitor model alignment and pipeline drift transparently.
* **Executive KPI Integration:** Engineered clear, overhead operational metrics calculating Fleet Active Volume, Total Critical Assets, and System Discrepancy averages into a single viewport.
* **Actionable Maintenance Leaderboard:** Built a dynamic data grid sorted strictly by lowest active asset lifecycles, providing field engineers with an instantaneous priority queue for maintenance planning.

---

## 📁 Project Directory Structure

```text
📁 Multi - Fleet Predictive Maintenance & RUL Analytics
 │
 ├── 📁 dashboards/      # Tableau Public workbook layouts and visual dashboard exports
 ├── 📁 data/            # Preprocessed production payloads (nasa_predictive_maintenance_inference.csv)
 └── 📁 notebooks/       # End-to-end Big Data pipelines and ML model progression notebooks
