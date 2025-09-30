# Diabetes Prediction Project

## Overview
Diabetes is a chronic condition that affects how the body processes blood sugar (glucose). Over time, high blood sugar can lead to serious health complications such as heart disease, vision loss, and kidney disease. Globally, diabetes rates have increased sharply, making early detection and prevention increasingly important.

This project uses predictive modeling to estimate the likelihood of an individual having diabetes based on health and demographic data. By working with multiple datasets and applying logistic regression, the project highlights how data analysis can help address this widespread public health issue.

---

## Objectives
- Build predictive models to estimate diabetes risk using multiple datasets  
- Identify key predictors across different populations  
- Compare model performance across datasets  
- Discuss ethical considerations of using health data

---

## Languages & Tools
- **Languages:** R  
- **Libraries:** ggplot2, dplyr  
- **Environment:** R Markdown  
- **Techniques:** Logistic Regression, Exploratory Data Analysis, Model Evaluation

---

## Datasets
Three datasets were analyzed:

1. **Pima Indians Dataset** – Health data from a few hundred women in Pima, India.  
   - Key predictors: Age, Glucose Levels, Number of Pregnancies.

2. **General Health Dataset** – A broader demographic including lifestyle and family history variables.  
   - Best predictors: Age, Family History, Physical Activity, Regular Medication Use.

3. **Large-Scale Health Dataset** – Over 6,000 entries with 22 variables, including health ratings and cardiovascular indicators.  
   - Best predictors: Age Range, General Health, Income, BMI, High Blood Pressure, Cholesterol, History of Heart Disease.

---

## Methodology
1. **Data Exploration** – Inspected distributions, handled missing values, and examined correlations.  
2. **Feature Selection** – Selected relevant predictors using correlation analysis and domain knowledge.  
3. **Model Building** – Created logistic regression models for each dataset.  
4. **Evaluation** – Assessed model performance using accuracy metrics and compared results across datasets.

---

## Key Findings
- Age was a consistent predictor across all datasets.  
- Models 1 and 3 achieved around **75% accuracy**; Model 2 reached approximately **89% accuracy**.  
- Different populations produced different key predictors, highlighting the importance of dataset context.

---

## Ethical Considerations
- **Bias** – Underrepresentation in datasets can lead to biased models and inaccurate predictions.  
- **Privacy** – Even anonymized health data can sometimes be re-identified, raising security concerns.  
- **Responsibility** – Using representative data and safeguarding privacy are essential for ethical health analytics.

---

## Conclusion
Predictive modeling offers valuable tools for identifying individuals at risk for diabetes, supporting earlier interventions and improved health outcomes. However, accuracy must be balanced with ethical responsibility, including representative data collection and strong privacy protections.

---
