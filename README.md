# Data Mining: Vehicle CO2 Emission Modeling and Prediction

Master's Coursework of Module *Data Engineering*.

## Project Overview


## Data Description


## Notebook Structure

Notebook1 Prepare Dataset
Readme: In this notebook, CO2 Emission data is preprocessed, and two types of dataset are saved for the following two work streams.

- **Content in this notebook:** Data Processing

    - Feature Engineering: Divide two Features: `Transmission` and `Model`

    - Data Encoding: Change all the categorical variable into dummy variable

    - Dataset Division: Split the two dataset into train and test dataset (set random seeed to maintain reprocducibility)

    - Dataset Saving: Save the four files: dataset1-train, dataset1-test, dataset2-train, dataset2-test.

- **Input/Output of this notebook:**

     - Input: *CO2 Emissions_Canada.csv*

     - Output: four csv files: 
     
        *Dataset1_train.csv*, *Dataset1_test.csv*,
        
        *Dataset2_train.csv*, *Dataset2_test.csv*

Note: In this part, data standerdization is not included. 

# Notebook 2-1: Predicting CO2 emissions using Neural Networks
Readme: In this notebook, NN models are constructed for CO2 Emission prediction, and the best model is selected and K-means validation is applied.

- **Notebook content**:
    - Design the architecture of NN and explore different model configuration

    - Tune hyperparameters and select the best model

- **Notebook Output**:

    - Best model file

    - The validation and test results of the best Neural Netwrok model

# Notebook 2-2: Predicting CO2 emissions using Regression Models
Readme: In this notebook, Regression models are constructed for CO2 Emission prediction, and the best model is selected and K-means validation is applied.

- **Regression Model in this Notebook**:

    - Linear Regression Lasso
     
    - Linear Regrssion Ridge Regression

    - Support Vector Machines

    - Decision Tree Regressor

    - Random Forest Regressor

    - Tune hyperparameters using grid search

- **Notebook Output**:

    - Model predicted CO2 emission

    - The validation and test results of the best regression model

# Notebook 2-2 Clustering Model Selection
Readme: In this notebook, clustering model is constructed, using three types of models to cluster.

- **Cluster Method this notebook:**

     - k-means clustering

     - DBSCAN clustering

     - Agglomerative clustering

- **Performance Metrics**:

    - ARI, NMI, and Cosine Similarity

Note: Different method has different ways to evaluate.

# Notebook 2-3 Classification Model and ROC
Readme: In this notebook, clasification model is implemented.

- **Classification Method this notebook:** Logistic Regression

- **Performance Metrics**:

    - ROC curve

    - Confusion Martix

    - Recall

Note: Different method has different ways to evaluate.

# Notebook 3 Evaluation 
**The Aim of this Notebook**

- Choose the best model between different models, checking risk of overfitting and performance.

- **Input**: different k-fold validation values of different models

- **Output**: Different model performance

- **Validation type**: Cross-validation (k-fold); split training dataset into training subset and validation subset

**Candidate Models**

- Optimal Neural Network Model

- Optimal Lasso Regressor

- Optimal Ridge Regressor

- Optimal Elastic_Net_Regressor

- Optimal Support Vector Regressor

- Optimal Decision Tree Regressor

- Optimal Random Forrests Regressor

**Model Generalizetion Performance Metric**

- **MSE, R2, MAE, MAPE**


## Usage
1. Clone or download the project  
2. Launch Jupyter Notebook in your local environment  
3. Run the notebook cells in sequence to reproduce the results