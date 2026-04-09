# assignments
ML Assignment
Task 1 — Label & Data Leakage
----------------------------
Label (Target Variable)
repeat_purchase_flag

Justification:
This column represents the outcome we are trying to predict — whether a customer makes a repeat purchase within 30 days.

Data Leakage Column
discount_used_on_repeat_order

Justification:
This feature contains information about the repeat purchase itself (future event), which would not be available at prediction time, causing data leakage.

Task 2 — Missing ML Workflow Steps
----------------------------------
Step 1: Data Cleaning & Preprocessing
Handling missing values, outliers, and scaling ensures the model learns meaningful patterns instead of noise.

Step 2: Train-Test Split (or Validation Setup)
Separating data prevents overfitting and allows proper evaluation of model performance on unseen data.
