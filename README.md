# CAREM: Continuity-Aware Maternal Risk Prediction System

CAREM is a machine learning-based decision-support system designed to assist healthcare workers in identifying maternal health risks using both current patient vitals and historical trends.

Unlike traditional systems that rely only on single-visit data, CAREM incorporates **continuity-aware analysis**, enabling detection of worsening or improving health conditions over time.

---

## 🚀 Key Features

- 🔍 Predicts maternal risk level: Low Risk, Mid Risk, High Risk
- 📊 Displays prediction confidence and class probabilities
- 🧠 Generates clinical recommendations based on risk and trends
- 🔄 Continuity-aware analysis using previous patient records
- 🗃️ Stores patient data in MySQL for longitudinal tracking
- 📈 Visualizes patient trends (BP, blood sugar, heart rate, risk)
- 📂 Patient history filtering and CSV export
- 🖥️ Interactive web interface using Streamlit

---

## 🧠 Problem Statement

Maternal health risk is often evaluated using a single snapshot of patient vitals. However, medical conditions evolve over time, and isolated measurements may fail to capture early deterioration.

CAREM addresses this gap by combining:
- Machine learning-based risk prediction
- Historical trend analysis
- Rule-enhanced clinical recommendations

---

## ⚙️ Tech Stack

- **Frontend:** Streamlit  
- **Backend:** Python  
- **Machine Learning:** Scikit-learn (Random Forest)  
- **Database:** MySQL  
- **Libraries:** Pandas, NumPy, Joblib, Matplotlib  

---

## 📁 Project Structure

```bash
CAREM-Maternal-Risk-Engine/
│
├── app/
│   ├── main.py
│   ├── pages/
│   │   ├── input_form.py
│   │   ├── risk_dashboard.py
│   │   └── patient_history.py
│   └── utils.py
│
├── backend/
│   └── services/
│       ├── continuity_analyzer.py
│       ├── data_validator.py
│       ├── recommendation.py
│       └── risk_calculator.py
│
├── model/
│   ├── train_model.py
│   ├── predict.py
│   ├── features.py
│   └── models/
│       ├── risk_model.pkl
│       ├── scaler.pkl
│       └── encoder.pkl
│
├── data/
│   └── raw/
│       └── maternal_data.csv
│
├── database/
│   ├── db_connection.py
│   ├── schema.sql
│   └── queries.py
│
├── images/
│   └── app_ui.png
│
├── .env.example
├── .gitignore
├── README.md
└── requirements.txt
```
---

## 📊 Dataset

The model is trained on maternal health data with the following features:

- Age  
- SystolicBP  
- DiastolicBP  
- BS (Blood Sugar)  
- BodyTemp  
- HeartRate  

Target variable:
- RiskLevel (Low Risk / Mid Risk / High Risk)

---

## 🔄 How It Works

1. User enters patient details through the UI  
2. Input is validated for acceptable medical ranges  
3. Data is preprocessed using scaler and encoder  
4. ML model predicts risk level and probabilities  
5. Continuity analyzer evaluates recent patient history  
6. Recommendation is generated based on risk + trend  
7. Record is stored in MySQL database  
8. Patient history and trends can be viewed and analyzed  

---

## 🔁 Continuity-Aware Analysis (Core Feature)

CAREM introduces a continuity layer that:

- Compares current patient vitals with recent visits  
- Detects patterns such as worsening or improving trends  
- Assigns a **trend status**:
  - Stable
  - Worsening
  - Critical Worsening
  - Improving  

- Adjusts recommendations accordingly  

This enables early detection of gradual deterioration, which may not be visible in single-visit predictions.

---

## 🗃️ Database

Patient records are stored in a MySQL table:

- Patient Name  
- Patient ID  
- Vitals (BP, Sugar, Temp, Heart Rate)  
- Predicted Risk Level  
- Recommendation  
- Timestamp  

This allows:
- historical tracking  
- trend visualization  
- continuity analysis  

---

## 🖥️ Running the Project

### 1. Clone repository

```bash
git clone https://github.com/atharvnautiyal/CAREM
cd CAREM-Maternal-Risk-Engine
```

2. Install dependencies
   
```bash
pip install -r requirements.txt
```

3. Set up MySQL
   
```bash
CREATE DATABASE carem_db;
USE carem_db;
```

4. Configure environment
Create a .env file:
```bash
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=carem_db
```

5. Train model (if needed)
   
```bash
python model/train_model.py
```

6. Run application
   
```bash
streamlit run app/main.py
```

📈 Future Improvements
```
REST API integration (FastAPI)
Mobile application (Flutter / React Native)
Alert system for risk escalation
Temporal models (LSTM-based prediction)
Integration with hospital EHR systems
Feature importance and explainability
```

⚠️ Disclaimer
```
This project is a prototype decision-support system developed for academic purposes.
It is not intended to replace professional medical advice, diagnosis, or treatment.
```
