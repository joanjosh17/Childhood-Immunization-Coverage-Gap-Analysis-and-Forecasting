# Childhood-Immunization-Coverage-Gap-Analysis-and-Forecasting

## Overview

Childhood immunization is one of the most effective public health interventions for preventing infectious diseases and reducing child mortality. However, disparities in vaccine access, healthcare infrastructure, socioeconomic conditions, and geographic barriers continue to create immunization coverage gaps, particularly in underserved populations.

This project applies data science, public health analytics, machine learning, and time-series forecasting to analyze childhood immunization coverage disparities using a realistic synthetic DHS/WHO/UNICEF-style dataset. The study identifies under-immunized populations, investigates key determinants of vaccination coverage, forecasts future immunization trends, and supports evidence-based public health decision-making.

The project demonstrates a complete end-to-end public health data science workflow, including exploratory data analysis (EDA), immunization disparity analysis, forecasting, predictive modeling, feature importance analysis, and public health interpretation.

### Objectives

The main objectives of this project are to:

Analyze childhood immunization coverage patterns
Identify immunization coverage gaps and disparities
Evaluate socioeconomic and healthcare determinants of vaccine uptake
Forecast future immunization trends
Predict under-immunized populations using machine learning
Generate actionable public health insights for intervention planning
Problem Statement

Despite global immunization initiatives, many children remain partially vaccinated or completely unvaccinated due to:

Limited healthcare accessibility
Geographic disparities
Low parental education
Poverty and socioeconomic inequality
Weak vaccination outreach systems
Limited healthcare infrastructure

Public health systems often struggle to proactively identify vulnerable populations and predict future coverage declines. This project explores how machine learning and forecasting techniques can improve childhood immunization monitoring and intervention strategies.

Dataset Description

This project uses a realistic synthetic childhood immunization dataset designed to resemble Demographic and Health Survey (DHS), WHO, and UNICEF immunization survey structures, while remaining fully synthetic and safe for public GitHub publication.

Dataset Characteristics
Observations: 15,000 child records
Features: 22 variables
Format: CSV / Excel
Type: Synthetic Public Health Dataset
Time Period: 2018–2025
Included Variables
Child Demographics
Child ID
Child Age (Months)
Child Sex
Region
Residence Type (Urban/Rural)
Household & Socioeconomic Indicators
Household Wealth Index
Household Size
Mother’s Education Level
Health Insurance
Healthcare Accessibility
Distance to Health Facility
Travel Time to Facility
Vaccination Outreach Program Availability
Immunization Variables
BCG Vaccine
Polio Vaccine (OPV)
Pentavalent Vaccine
Measles Vaccine
Hepatitis B Vaccine
Missed Vaccine Count
Fully Immunized Child
Time-Series Variables
Year
Month
Target Variable

coverage_gap

0 → Fully Immunized
1 → Immunization Coverage Gap
Methodology
1. Data Collection

A realistic synthetic immunization dataset was generated to simulate WHO/UNICEF/DHS childhood vaccination survey structures.

2. Data Quality Assessment

The project performs:

Missing value assessment
Duplicate detection
Dataset validation
Descriptive statistical analysis
3. Exploratory Data Analysis (EDA)

EDA was conducted to uncover vaccination disparities and healthcare inequities.

Key Visualizations
Fully immunized child distribution
Child age distribution
Immunization coverage by region
Urban vs rural immunization disparities
Mother’s education vs vaccination uptake
Household wealth vs coverage
Missed vaccine distribution
Correlation heatmap
4. Coverage Gap Analysis

The project evaluates:

Regions with the highest immunization gaps
Population groups at elevated vaccination risk
Healthcare access disparities
Socioeconomic inequalities affecting coverage
5. Immunization Forecasting

Time-series forecasting is used to predict future immunization coverage trends.

Forecasting techniques include:

Exponential Smoothing
Trend Analysis
Seasonal Pattern Detection

This enables simulation of future vaccination coverage trajectories for planning and intervention purposes.

6. Data Preprocessing

Preprocessing steps include:

Label Encoding categorical variables
Feature engineering
Feature-target separation
Train-test splitting
Class imbalance handling using SMOTE
7. Machine Learning Modeling

Three machine learning models were implemented to predict immunization coverage gaps.

Logistic Regression

Used as a baseline interpretable classification model.

Random Forest Classifier

Used for nonlinear relationships and feature importance analysis.

Gradient Boosting Classifier

Used to improve predictive performance through ensemble learning.

8. Model Evaluation

Models were evaluated using:

Accuracy
Precision
Recall
F1 Score
ROC-AUC Score
Confusion Matrix
ROC Curves
9. Feature Importance Analysis

Feature importance analysis identifies the strongest predictors of incomplete childhood immunization.

Potential high-impact predictors include:

Mother’s education
Household wealth
Healthcare accessibility
Rural residence
Vaccination outreach programs
Distance to healthcare facilities
Technologies Used
Programming Language
Python
Data Science Libraries
Pandas
NumPy
Matplotlib
Scikit-learn
Statsmodels
Imbalanced-learn (SMOTE)
Project Structure
Childhood-Immunization-Coverage-Gap-Analysis-and-Forecasting/
│
├── data/
│   ├── childhood_immunization_coverage_gap_dataset.csv
│
├── outputs/
│   ├── immunization_predictions.csv
│   ├── figures/
│
├── src/
│   ├── childhood_immunization_model.py
│
├── README.md
│
└── requirements.txt
Installation

Clone the repository:

git clone https://github.com/yourusername/Childhood-Immunization-Coverage-Gap-Analysis-and-Forecasting.git

Navigate into the project directory:

cd Childhood-Immunization-Coverage-Gap-Analysis-and-Forecasting

Install dependencies:

pip install -r requirements.txt
Usage

Run the project:

python childhood_immunization_model.py

The script will:

Load the synthetic dataset
Perform exploratory data analysis
Analyze immunization coverage disparities
Forecast future immunization trends
Train machine learning models
Evaluate predictive performance
Generate visualizations
Export prediction results
Sample Outputs
Visualizations

The project generates:

Immunization coverage charts
Regional disparity analysis
Urban vs rural comparisons
Vaccine completion trends
Correlation heatmaps
Forecasting plots
Confusion matrices
ROC curves
Feature importance plots
Exported Results
immunization_predictions.csv

Contains:

Actual coverage gap
Predicted coverage gap
Coverage gap probability scores
Key Public Health Insights

This project highlights important childhood vaccination findings:

Healthcare accessibility strongly affects vaccine uptake
Rural populations may experience larger immunization gaps
Maternal education significantly influences vaccination completion
Household wealth disparities contribute to incomplete immunization
Vaccination outreach programs improve immunization coverage
Forecasting can strengthen future immunization planning and policy decisions
Future Improvements

Potential project extensions include:

Integration of real DHS/WHO immunization datasets
Geographic GIS immunization mapping
Explainable AI using SHAP values
Hyperparameter tuning
Dashboard deployment with Streamlit
Advanced forecasting using Prophet or ARIMA
Deep learning classification models
Ethical Considerations

This project uses fully synthetic public health data and contains no real patient information.

It is intended strictly for:

Educational purposes
Public health analytics
Research demonstration
Data science portfolio development

## Author

Joshua Joan
Data Scientist | Public Health Analytics | Machine Learning

If you found this project useful, consider giving the repository a ⭐.
