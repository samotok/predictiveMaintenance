# Predictive Maintenance Analytics Project

## Overview
This project demonstrates a complete predictive maintenance workflow — from raw industrial sensor data to model training and visualization in Power BI.

The aim is to predict machine failures using parameters like temperature, torque, rotational speed, and tool wear.

## Structure
```
predictive_maintenance/
│
├── data/
│   ├── maintenance.csv               # Raw dataset (from Kaggle)
│   └── maintenance_clean.csv         # Cleaned dataset
│
├── notebooks/
│   ├── dataCleaning.ipynb            # Data cleaning and preprocessing
│   ├── exploratoryAnalysis.ipynb     # Exploratory data analysis
│   └── modelTraining.ipynb           # Model training and evaluation
│
├── models/
│   ├── random_forest.pkl             # Saved trained model
│   ├── feature_importance.csv        # Feature importance scores
│   └── test_scored.csv               # Predictions and probabilities for Power BI
│
└── README.md
```

## Tools Used
- Python (pandas, numpy, matplotlib, scikit-learn, joblib)
- Power BI (visualization dashboard)
- Jupyter Notebook

## Workflow
1. **Data Cleaning:** Handle missing values, convert types, and remove duplicates.  
2. **Exploratory Analysis:** Visualize trends and correlations between features.  
3. **Model Training:** Train Logistic Regression and Random Forest classifiers.  
4. **Export Results:** Save predictions to CSV for visualization.  
5. **Power BI Dashboard:** Load `models/test_scored.csv` to explore results.

## Dataset
Dataset source: [Kaggle — Machine Predictive Maintenance Classification](https://www.kaggle.com/datasets/shivamb/machine-predictive-maintenance-classification)

## Running the Project
1. Place the Kaggle dataset at `data/maintenance.csv`.  
2. Run notebooks in order: data cleaning → analysis → model training.  
3. Load `models/test_scored.csv` into Power BI.  
4. Create visuals for failure probabilities, model performance, and key sensor trends.

## Example Insights
- High torque and tool wear increase failure likelihood.  
- Process temperature correlates with mechanical overstrain.  
- Random Forest shows high recall and reliable classification accuracy.

## Author
Created by Vadim — for Data Analytics placement preparation.
