# Bank Marketing Campaign Prediction

## Project Overview
This project focuses on predicting whether a customer will subscribe to a term deposit based on past marketing campaign data. The goal is to help banks improve their marketing efficiency by identifying high-probability customers and optimizing campaign strategies using machine learning.

---

## Dataset Description
The dataset contains customer demographic information, previous campaign outcomes, contact history, and economic indicators. These features are used to understand customer behavior and predict subscription outcomes.

---

## Approach
The project follows a complete end-to-end machine learning pipeline:

- Data loading and preprocessing  
- Exploratory Data Analysis (EDA)  
- Feature engineering and encoding  
- Model building and evaluation  
- Model comparison and selection  
- Business insights and recommendations  

---

## Models Used
- Logistic Regression  
- Decision Tree Classifier  
- Random Forest Classifier  

---

## Model Comparison Summary

| Model | Accuracy |
|------|----------|
| Logistic Regression | ~89.6% |
| Decision Tree | ~89.6% |
| Random Forest | ~89.7% |

**Final Model Selected:** Random Forest Classifier  
The Random Forest model was chosen due to its slightly better performance, stability, and ability to provide meaningful feature importance for business interpretation.

---

## Business Insights and Recommendations

### Focus on Customers with Successful Previous Campaigns
Customers who had successful outcomes in previous campaigns show a higher likelihood of subscribing again. Retargeting these customers with personalized offers can significantly improve conversion rates.

### Avoid Excessive Customer Contact
A high number of contacts negatively impacts customer response. Limiting the number of calls per customer and optimizing contact frequency can reduce customer irritation.

### Use Economic Indicators to Time Campaigns
Macroeconomic features such as euribor3m and number of employees play a significant role in predictions. Campaigns should be aligned with favorable economic conditions to maximize effectiveness.

### Customer Segmentation Based on Age
Age strongly influences subscription behavior. Segmenting customers by age groups and tailoring marketing messages can improve engagement.

---

## Challenges Faced

### Data Leakage Risk
The `duration` feature could lead to unrealistic predictions as it is known only after a call ends.  
**Solution:** The feature was removed before model training.

### Handling Categorical Variables
Multiple categorical features increased model complexity.  
**Solution:** One-hot encoding with `drop_first=True` was applied.

### Model Selection
Multiple models showed similar accuracy.  
**Solution:** Random Forest was selected for better robustness and interpretability.

---

## Tools & Technologies
- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib / Seaborn  
- Jupyter Notebook  

---

## Conclusion
This project demonstrates how machine learning can be effectively applied to bank marketing data to predict customer behavior. By combining predictive modeling with business insights, the solution helps banks optimize campaign strategies, reduce unnecessary outreach, and improve customer conversion rates.
