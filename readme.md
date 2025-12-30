# Random Forest Classifier — Titanic Survival Prediction

This repository contains a **Random Forest machine learning model** built in Python to predict survival outcomes on the Titanic — from the classic **Titanic: Machine Learning from Disaster** dataset on Kaggle. :contentReference[oaicite:0]{index=0}

---

##  Project Summary

- **Algorithm:** Random Forest Classifier  
- **Task:** Binary Classification  
- **Dataset:** Titanic (Kaggle)  
- **Language:** Python  
- **Libraries:** pandas, numpy, scikit-learn  

The goal is to predict whether a passenger survived or not using features like gender, age, fare, passenger class, and port of embarkation.

---

##  Dataset

The model uses the `train.csv` file from Kaggle’s Titanic dataset:

- `Survived` – Target label (0 = did not survive, 1 = survived)  
- Input features:
  - `Pclass`, `Sex`, `Age`, `Fare`, `Embarked`

This dataset is part of the Titanic: Machine Learning from Disaster competition. :contentReference[oaicite:1]{index=1}

---

## Model Overview

**Random Forest** is an ensemble of many decision trees.  
- It trains multiple trees on different subsets of data and features  
- Aggregates results for better performance  
- Reduces overfitting compared to a single decision tree

This model uses:
- `n_estimators=100` (number of trees)  
- `max_depth=8` to control depth

---

## Project Workflow

1. Load and inspect data  
2. Handle missing values (Age, Embarked)  
3. Encode categorical variables (`Sex`, `Embarked`)  
4. Split into training and test sets  
5. Train Random Forest model  
6. Evaluate performance with accuracy, confusion matrix, and classification report

---

##  How to Run

1. Clone this repo:
   ```bash
   git clone https://github.com/vijay-illuru/random-forest.git
   cd random-forest
