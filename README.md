## 🎯 Objective
To develop an AI-driven forecasting model that predicts short-term energy demand using time-series and weather data.  
The outputs serve as predictive inputs for blockchain-based energy trading in the next system stage.

---

## 🧩 Project Overview
This project is part of a **three-step collaborative workflow**:

| Step | Owner | Description |
|------|--------|-------------|
| 1 | Harini | Data collection, preprocessing, and feature engineering |
| 2 | Chatura | Forecasting model using Prophet (baseline) and LSTM (deep learning) |
| 3 | Divya Bala | Blockchain integration for secure, traceable energy trading |

Your work (Step 2) focuses on building, evaluating, and preparing a reliable forecasting model.

---

## 🧠 Methodology

### **1. Data Acquisition & Preparation**
- Input file: `data/energy_features.csv`
- Time frequency: Hourly
- Date range: January 2024 – June 2024
- Key attributes:
  - `timestamp` — DateTime of record  
  - `demand` — Energy demand value  
  - `temp`, `humidity`, `wind_speed` — Weather predictors  s

---

### **2. Exploratory Data Analysis (EDA)**
- Checked for missing/null values and statistical distributions  
- Visualized energy demand trends over time  
- Observed seasonal and daily variation patterns  

---

### **3. Baseline Forecast (Prophet)**
- Implemented using Facebook Prophet to establish a reference model  
- Captured overall daily and weekly seasonality  
- Produced a 24-hour ahead forecast  

**Result:**  
> RMSE = **188.39**

---

### **4. Deep Learning Forecast (LSTM)**
- Scaled numerical features using `MinMaxScaler`  
- Created sliding 24-hour input windows to predict the next hour’s demand  
- Model architecture:
  - 1 × LSTM (64 units)
  - 1 × Dropout (0.2)
  - 1 × Dense (1 unit output)
- Trained for 20 epochs, validation split = 0.1  

**Result:**  
> RMSE = **0.0682**

✅ Significantly lower error compared to the baseline, indicating robust pattern recognition and improved short-term forecasting.

---

## 📊 Performance Comparison

| Model | RMSE | Remarks |
|--------|------|---------|
| Prophet (Baseline) | 188.39 | Captures general seasonality and trend only |
| LSTM (Deep Learning) | 0.0682 | Learns fine-grained temporal and weather dependencies |

---

## 📁 Directory Structure
