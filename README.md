# Introduction to Machine Learning – Model Validation Exercise

This notebook is part of the **Introduction to Machine Learning** course.  
It focuses on **model validation**, which is essential for evaluating how well a model generalizes to unseen data.

## 📘 Overview
We used the **Iowa Housing Dataset** (`train.csv`) to predict home sale prices with a **Decision Tree Regressor**.  
The workflow included:
1. **Data Preparation**
   - Loaded dataset with `pandas`
   - Selected features:  
     `LotArea, YearBuilt, 1stFlrSF, 2ndFlrSF, FullBath, BedroomAbvGr, TotRmsAbvGrd`
   - Defined target variable (`SalePrice`)

2. **In-Sample Predictions**
   - Trained a Decision Tree on all data
   - Compared predictions with actual prices for the first few rows
   - Observed that predictions matched perfectly (overfitting risk)

3. **Validation Split**
   - Used `train_test_split` with `random_state=1` to create training and validation sets
   - Trained a new model only on the training set

4. **Validation Predictions**
   - Generated predictions for validation data
   - Compared with actual prices  
   - Noticed predictions differ from training predictions (expected, since model hasn’t seen this data)

5. **Error Measurement**
   - Calculated **Mean Absolute Error (MAE)**:  
     ```python
     from sklearn.metrics import mean_absolute_error
     val_mae = mean_absolute_error(val_y, val_predictions)
     ```
   - MAE provided a numeric measure of model performance

## Key Skills Learned

- Why **validation data** is necessary (prevents overfitting)
- How to split data into training and validation sets
- How to make predictions with unseen data
- Using **Mean Absolute Error (MAE)** as an evaluation metric

### Acknowledgments
This notebook is part of Kaggle Learn’s **Intro to Machine Learning** course.  
