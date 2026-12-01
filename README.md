# 🔧 IoT Sensor-Based Predictive Maintenance System

## 📌 Project Overview

The **IoT Sensor-Based Predictive Maintenance System** is a machine learning project designed to predict potential catastrophic machine failures using real-time IoT sensor data.

Industrial machines generate continuous sensor readings such as temperature, vibration, and voltage. Abnormal changes in these parameters can indicate potential equipment problems.

This project analyzes historical sensor data, identifies abnormal operating patterns, and builds a predictive machine learning model to forecast whether a machine failure may occur within the next 24 hours.

The primary objective is to enable proactive maintenance, minimize unexpected equipment breakdowns, reduce maintenance costs, and improve operational efficiency.

## 🎯 Problem Statement

Unexpected industrial machine failures can result in:

- Production downtime.
- Increased maintenance costs.
- Equipment damage.
- Reduced operational efficiency.
- Potential safety risks.

Traditional maintenance approaches, such as reactive and scheduled maintenance, may not identify failures early enough.

This project addresses the problem by using IoT sensor data and machine learning techniques to predict potential catastrophic failures before they occur.

## 💡 Project Objectives

- Analyze IoT sensor readings to understand machine operating conditions.
- Identify abnormal temperature and vibration patterns.
- Detect potential failure-related sensor behavior.
- Perform feature engineering using rolling statistics and sensor changes.
- Develop a machine learning model to predict failures within the next 24 hours.
- Evaluate model performance using appropriate classification metrics.
- Support proactive maintenance decisions through early warnings.

## 📊 Dataset Description

The dataset contains **10,000 records** of hourly IoT sensor readings collected between January 2023 and February 2024.

| Feature | Description |
|---|---|
| Timestamp | Date and time of sensor reading |
| Sensor_Temp_C | Machine temperature in Celsius |
| Sensor_Vibration_mm | Machine vibration measurement |
| Sensor_Voltage_V | Machine voltage measurement |
| Catastrophic_Failure | Indicates whether a failure occurred |
| Temperature_Change | Change in temperature |
| Time_Interval | Time difference between readings |
| Heating_Rate | Rate of temperature increase |

**Dataset characteristics:**
- Total records: 10,000
- Sampling frequency: 1 hour
- Original failure records: 15
- Normal records: 9,985
- Highly imbalanced classification dataset.

## 🛠️ Technologies and Tools

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Exploratory data analysis |
| Scikit-learn | Machine learning and evaluation |
| Random Forest | Predictive modeling |
| Google colab Notebook | Development and experimentation |

## 🔍 Project Workflow

### 1. Data Collection and Preprocessing
- Loaded the IoT sensor dataset.
- Examined dataset structure and data types.
- Checked missing values and duplicate timestamps.
- Converted timestamps into appropriate datetime format.
- Sorted records chronologically.

### 2. Exploratory Data Analysis (EDA)
- Analyzed temperature, vibration, and voltage distributions.
- Examined sensor behavior during normal and failure conditions.
- Identified abnormal sensor readings.
- Investigated failure patterns and trends.

### 3. Feature Engineering
Created additional features to capture machine behavior over time:

- Temperature Change: Identifies changes in machine temperature.
- Temperature Rolling Mean (12 Hours): Captures average temperature behavior over the previous 12 hours.
- Vibration Rolling Standard Deviation (12 Hours): Measures vibration fluctuations.
- Vibration Change: Captures changes in vibration levels.

### 4. Anomaly Detection and Alert Analysis

Used sensor-based thresholds to identify abnormal machine conditions.

- Identified abnormal temperature and vibration readings.
- Generated alert episodes based on sensor conditions.
- Compared detected alerts with actual failure timestamps.
- Successfully associated all 15 unique failure timestamps with alert episodes.

### 5. Predictive Modeling

Developed a **Random Forest Classifier** to predict whether a catastrophic failure would occur within the next 24 hours.

**Target variable:** `Failure_in_24_Hours`

Selected features:
- Sensor_Temp_C
- Sensor_Vibration_mm
- Sensor_Voltage_V
- Temperature_Change
- Vibration_Change_1h
- Temperature_Rolling_Mean_12h
- Vibration_Rolling_Std_12h

Applied class weighting to address the highly imbalanced dataset.

Used chronological train-test splitting to preserve the time-series order and avoid random data leakage.

### 6. Model Evaluation and Threshold Optimization

Since catastrophic failures are rare, accuracy alone is not sufficient to evaluate the model.

Validation-based threshold tuning was performed to identify a suitable classification threshold.

**Final selected probability threshold: 0.15**

This threshold prioritizes detecting actual failures while reducing missed failure events.

## 📈 Model Performance

The final Random Forest model was evaluated on the chronological test dataset.

**Confusion Matrix (Threshold = 0.15)**

```text
[[1973   17]
 [   0    3]]
```

| Metric | Failure Class (1) |
|---|---:|
| Precision | 0.15 |
| Recall | 1.00 |
| F1-Score | 0.26 |

**Overall Accuracy: 99%**

### Performance Interpretation

- True Negatives: 1,973
- False Positives: 17
- False Negatives: 0
- True Positives: 3

The model successfully detected all 3 actual failures in the test dataset, achieving **100% recall**.

There were no missed failure events in the test set.

The model generated 17 false-positive alerts, indicating that some normal operating periods were classified as potential failures.

For predictive maintenance applications, identifying potential failures early is particularly important because missing an actual catastrophic failure can have significant operational consequences.

*Note: The test set contains only 3 positive failure cases, so the reported performance should be interpreted cautiously. Further validation on larger datasets is recommended.*

## 🏆 Key Achievements

- Analyzed 10,000 hourly IoT sensor records.
- Engineered time-based sensor features using rolling statistics.
- Identified abnormal sensor patterns associated with machine failures.
- Matched all 15 unique historical failure timestamps with detected alert episodes.
- Developed a Random Forest predictive maintenance model.
- Implemented chronological train-test splitting.
- Applied validation-based probability threshold optimization.
- Achieved 100% recall on the test set at a threshold of 0.15.

## 📁 Project Structure

```text
IoT-Predictive-Maintenance/
│
├── data/
│   └── sensor_dataset.csv
│
├── notebooks/
│   └── predictive_maintenance.ipynb
│
├── screenshots/
│   ├── Long term Analysis.png
│   ├── Feature Imporatance.png
│   └── Temperature Vs 12-h Rolling mean and 12-h Rolling Std.devitaion.png
│
├── reports/
│   └── project_report.pdf
│
├── README.md
```

*Adjust the folder and file names according to your actual GitHub repository.*

## 🚀 How to Run the Project

This project was developed using **Google Colab**.

1. Clone or download this GitHub repository.
2. Download the project notebook (`.ipynb`) from the repository.
3. Open [Google Colab](https://colab.research.google.com/).
4. Select **File → Upload Notebook**.
5. Upload the downloaded `.ipynb` file.
6. Upload the dataset when prompted or mount Google Drive if the dataset is stored there.
7. Run the notebook cells sequentially to reproduce the analysis and model results.

**Note:** Make sure the dataset path in the notebook matches the location where you upload the dataset.

## 🔮 Future Enhancements

- Integrate live IoT sensor data streams.
- Develop a real-time machine monitoring dashboard.
- Implement automated alerts for abnormal sensor readings.
- Explore advanced time-series forecasting techniques.
- Test the model using larger and more diverse industrial datasets.
- Deploy the predictive model using Streamlit or FastAPI.

## 👩‍💻 Author

**Indhumathy Thangavelu**

Aspiring Data Scientist | Data Analyst | SQL Developer

- LinkedIn: https://www.linkedin.com/in/indhumathy-thangavelu-a54018302
- GitHub: https://github.com/indhu-coder

---

⭐ If you find this project interesting, feel free to explore the repository!
