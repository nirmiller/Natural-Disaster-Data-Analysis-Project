# Natural-Disaster-Data-Analysis-Project
Can machine learning help cities prepare for natural disasters? This project uses historical disaster data to predict recovery costs and fatalities before a disaster strikes.

# Predicting Natural Disaster Recovery Costs and Fatalities

A machine learning project that predicts the economic impact and human cost of natural disasters using historical disaster data from the EM-DAT International Disaster Database.

## Overview

Natural disasters cause tens of thousands of deaths annually and result in hundreds of billions of dollars in recovery costs worldwide.

This project explores whether a predictive model can estimate:

- Total recovery cost (USD)
- Total fatalities

using only information that may be available before or shortly after a disaster occurs.

The goal is to provide a forecasting tool that could help governments and emergency response agencies allocate resources more effectively.

---

## Dataset

Source:

- EM-DAT: The International Disaster Database
- Time range: 2000–2025

Original dataset size:

- 16,497 disaster events

Disaster categories analyzed:

- Floods
- Earthquakes
- Storms
- Wildfires

Features included:

### Input Features

- Disaster magnitude
- Population affected

### Target Variables

- Total recovery cost (USD)
- Total fatalities

After cleaning and preprocessing, the final dataset contained:

- 1,062 disaster events

---

## Data Preprocessing

Several preprocessing steps were required due to large differences in disaster scales and significant outliers.

### Cleaning

- Removed duplicate entries
- Removed missing values
- Filtered incomplete records

### Feature Engineering

- Log transformation of:
  - Recovery costs
  - Fatalities
  - Population affected

- Disaster-specific normalization of magnitude scales

### Outlier Handling

- Removed extreme magnitude outliers
- Applied MinMax scaling

---

## Model

### Multi-Output Random Forest Regression

The project uses a Multi-Output Random Forest Regressor implemented in Scikit-Learn.

Reasons for choosing Random Forests:

- Robust to noisy data
- Handles nonlinear relationships
- Resistant to overfitting
- Supports multi-target prediction

The model simultaneously predicts:

1. Log Total Recovery Cost
2. Log Total Fatalities

using a shared ensemble of decision trees.

---

## Evaluation Metrics

Model performance was evaluated using:

- Root Mean Squared Error (RMSE)
- R² Score
- Median Absolute Error (MedAE)

### Results

| Metric | Value |
|----------|---------|
| RMSE | 2.252 |
| R² | 0.293 |
| MedAE | 1.434 |

The model successfully captured overall trends in disaster severity, although prediction accuracy remained limited by the highly chaotic and heterogeneous nature of global disaster data.

---

## Example Prediction Performance

Predicted vs Actual values were compared for both recovery cost and fatalities.

A perfect model would place all points along the diagonal line.

The model demonstrates moderate predictive power and captures the overall trend despite substantial variability in the dataset.

![Predicted vs Actual](images/images/predicted_vs_actual.png)

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-Learn
- Matplotlib
- Seaborn

---

## Key Challenges

Several factors limited prediction accuracy:

- Different disaster types use different magnitude scales
- Natural disasters exhibit highly nonlinear behavior
- Geographic and economic factors were unavailable
- Inflation and regional cost differences affect recovery estimates

---

## Future Improvements

Potential extensions include:

- Training separate models for each disaster type
- Incorporating city GDP and economic indicators
- Adjusting costs for inflation
- Including geographic and infrastructure features
- Testing gradient boosting and XGBoost approaches

---

## Repository Structure

