# Airline Passenger Satisfaction Prediction

## Overview

This project analyzes and predicts airline passenger satisfaction using machine learning techniques. The study examines various factors that influence passenger experience, including service quality ratings, delays, flight characteristics, and passenger demographics to build predictive models for customer satisfaction.

## Project Description

The project implements a comprehensive data science pipeline to understand passenger satisfaction patterns and build accurate prediction models. The analysis includes extensive exploratory data analysis (EDA), data preprocessing, feature engineering, and machine learning model development and comparison.

### Key Components:

1. **Data Analysis and Preprocessing**
   - Handled missing values in arrival delay data using mean imputation
   - Removed duplicate entries and irrelevant columns
   - Applied outlier removal for departure delays using IQR method
   - Addressed class imbalance using SMOTE (Synthetic Minority Oversampling Technique)

2. **Exploratory Data Analysis**
   - Analyzed distribution of passenger demographics and travel characteristics
   - Examined service quality ratings across different categories
   - Investigated correlation between delays and satisfaction levels
   - Created comprehensive visualizations including histograms, box plots, and correlation heatmaps

3. **Feature Engineering**
   - Encoded categorical variables using one-hot encoding
   - Standardized numerical features for better model performance
   - Removed highly correlated features to prevent multicollinearity
   - Selected relevant features based on correlation with target variable

4. **Machine Learning Models**
   - Implemented and compared three classification algorithms:
     - Logistic Regression
     - Random Forest Classifier
     - XGBoost Classifier

## Dataset Information

- **Training Set**: 103,904 passenger records
- **Test Set**: 25,976 passenger records
- **Features**: 23 attributes including demographics, travel details, and service ratings
- **Target Variable**: Binary satisfaction (satisfied vs neutral/dissatisfied)

### Key Features:
- Passenger demographics (age, gender, customer type)
- Travel details (class, flight distance, travel type)
- Service quality ratings (1-5 scale) for various aspects like WiFi, entertainment, comfort
- Delay information (departure and arrival delays in minutes)

## Key Deliverables

### 1. Data Insights
- **Class Imbalance**: 56.7% passengers reported neutral/dissatisfied vs 43.3% satisfied
- **Service Quality Impact**: Higher ratings (4-5) for WiFi, entertainment, and comfort strongly correlate with satisfaction
- **Delay Effects**: Both departure and arrival delays significantly impact satisfaction negatively
- **Demographics**: Middle-aged passengers (30-50) show higher satisfaction rates

### 2. Model Performance Comparison

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|-------|----------|-----------|---------|-----------|---------|
| Logistic Regression | 0.8821 | 0.8649 | 0.8525 | 0.8587 | 0.9524 |
| Random Forest | 0.9644 | 0.9569 | 0.9540 | 0.9554 | 0.9951 |
| XGBoost | 0.9674 | 0.9620 | 0.9575 | 0.9597 | 0.9958 |

### 3. Model Outputs
- Trained machine learning models capable of predicting passenger satisfaction
- Feature importance analysis showing key satisfaction drivers
- Comprehensive evaluation metrics and visualizations
- ROC curves comparing model performance

## Results and Conclusions

### Best Performing Model
**XGBoost Classifier** emerged as the top performer with:
- **96.74% accuracy** in predicting passenger satisfaction
- **96.58% ROC-AUC score** indicating excellent discriminative ability
- Balanced precision and recall scores (~96%)

### Key Findings

1. **Service Quality is Critical**: Ratings for inflight entertainment, WiFi service, seat comfort, and online boarding are among the strongest predictors of satisfaction.

2. **Delays Matter**: Both departure and arrival delays show strong negative correlation with satisfaction, with departure delays having slightly more impact on overall experience.

3. **Customer Segmentation**: Business travelers and loyal customers tend to have different satisfaction patterns, suggesting the need for targeted service improvements.

4. **Class-based Differences**: Business class passengers generally report higher satisfaction levels, likely due to enhanced service and comfort amenities.

### Business Implications

- **Service Investment**: Focus on improving WiFi quality, entertainment systems, and seat comfort to maximize satisfaction
- **Operational Efficiency**: Minimize departure delays through better scheduling and ground operations
- **Targeted Improvements**: Develop class-specific and customer-type-specific service enhancement strategies
- **Predictive Capability**: Use the model to identify at-risk passengers and proactively address their concerns

### Technical Achievements

- Successfully handled imbalanced dataset using SMOTE
- Achieved high predictive accuracy (96.74%) suitable for business deployment
- Created interpretable models that provide actionable insights for airline management
- Implemented robust preprocessing pipeline that can handle new data efficiently

The project demonstrates the effectiveness of machine learning in understanding customer satisfaction patterns and provides a practical tool for airlines to improve passenger experience and operational decision-making.