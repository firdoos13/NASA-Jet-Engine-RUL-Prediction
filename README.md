# NASA Jet Engine Remaining Useful Life (RUL) Prediction

## Individual Machine Learning Project

**Student:** Siddiqa Firdoos  
**Project:** NASA Jet Engine Remaining Useful Life (RUL) Prediction  
**Type:** Individual Machine Learning Regression Project  
**Platform:** Google Colab  
**Repository:** GitHub

---

## 1. Project Overview

This individual Machine Learning project focuses on predicting the **Remaining Useful Life (RUL)** of NASA jet engines using engine sensor and operational data.

Remaining Useful Life represents the estimated number of operating cycles an engine can continue to operate before reaching the end of its useful life.

The project analyses engine degradation behaviour through sensor data and develops Machine Learning regression models to estimate RUL. The final prediction results are also integrated into a visual monitoring dashboard to make the results easier to understand.

---

## 2. Problem Statement

Jet engines operate under demanding conditions, and their performance can gradually degrade over time.

Unexpected engine failure can result in safety risks, maintenance costs, operational delays, and equipment downtime.

Traditional maintenance approaches may rely on fixed schedules or reactive maintenance. A predictive-maintenance approach can instead use sensor data and Machine Learning to estimate the remaining useful life of an engine.

Therefore, this project aims to develop a Machine Learning-based system that can:

- Analyse engine sensor data.
- Identify degradation patterns.
- Engineer useful sensor features.
- Predict Remaining Useful Life.
- Compare different regression models.
- Identify important predictive features.
- Generate test-engine RUL predictions.
- Present prediction results through a monitoring dashboard.

---

## 3. Project Objectives

The main objectives of this individual project are:

- To understand the NASA jet-engine degradation dataset.
- To pre-process and prepare the engine sensor data.
- To perform Exploratory Data Analysis (EDA).
- To analyse sensor behaviour across operating cycles.
- To understand engine degradation patterns.
- To prepare the RUL prediction target.
- To perform time-series-oriented analysis.
- To engineer meaningful sensor features.
- To develop Machine Learning regression models.
- To compare multiple regression models.
- To evaluate models using MAE, RMSE and R².
- To select a final RUL prediction model.
- To analyse feature importance.
- To generate RUL predictions on test data.
- To save the final trained model.
- To integrate prediction results into a monitoring dashboard.

---

## 4. Dataset

The project uses the **NASA jet-engine degradation dataset** for Remaining Useful Life prediction.

The dataset contains engine operating-cycle information together with multiple sensor measurements. The sensor readings represent different operating and degradation characteristics of the engines.

The dataset is used to analyse how sensor measurements change as an engine progresses through its operating cycles.

### Dataset Information

The project works with:

- Training engine data
- Testing engine data
- RUL target data
- Engine/unit identifiers
- Operating-cycle information
- Multiple sensor measurements

The raw NASA dataset is **not included in this GitHub repository because of file-size limitations**.

---

## 5. Machine Learning Task

This project is treated as a **regression problem**.

### Input

Engine operating information and engineered sensor features.

### Target

**Remaining Useful Life (RUL)**

### Output

Predicted RUL value for each test engine.

The predicted RUL can be used to understand the estimated remaining operating life of an engine and support predictive-maintenance decisions.

---

## 6. Project Methodology

The complete project workflow is:

```text
Data Collection
      ↓
Data Pre-processing
      ↓
Exploratory Data Analysis (EDA)
      ↓
Sensor Data and Time-Series Analysis
      ↓
Feature Engineering
      ↓
Machine Learning Model Development
      ↓
Feature Importance
      ↓
Test RUL Prediction
      ↓
Model Saving
      ↓
Dashboard Integration
      ↓
Results
      ↓
Benefits
      ↓
Conclusion
