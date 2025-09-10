# Anomaly-Detection-in-Predictive-Maintenance
This repository contains the code accompanying the master thesis titled **"Explainable Anomaly Detection in Predictive Maintenance Using Shapelet Transform" (2024)**. The thesis was completed at the **Department of Computer and Systems Sciences, Stockholm University** for the **MSc in Artificial Intelligence**.  

## Abstract
In the era of Industry 4.0, predictive maintenance is essential for improving equipment reliability and reducing operating costs. 
This project focuses on **anomaly detection in heavy truck components** using the **Shapelet Transform** method. The dataset comes from **time series sensor data provided by SCANIA**.  

The main steps of the project are:  
1. **Shapelet extraction:** Identify subsequences with strong classification capabilities.  
2. **Feature vector creation:** Convert shapelets into features using Euclidean distance.  
3. **Model training:** Train multiple classifiers, including Decision Tree, Random Forest, SVM, Gradient Boosting, XGBoost, and Logistic Regression.  
4. **Hyperparameter optimization:** Apply a genetic algorithm to improve model performance.  
5. **Evaluation:** Measure performance using accuracy, precision, recall, F1-score, and AUC-ROC.  

**Results:** Decision Tree, Random Forest, Gradient Boosting, and XGBoost perform well, with **Random Forest achieving the best performance** (accuracy and recall over 96%).  


