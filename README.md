# Vehicle CO₂ Emission Modeling and Prediction
*Master’s Coursework – Data Engineering*

## 1. Project Overview
This project builds a comprehensive machine learning framework to analyze, model, and predict vehicle CO₂ emissions using Canadian vehicle specification data. 
Multiple machine learning models—including neural networks, regression models, clustering techniques, and classification models—are developed and compared. 

The workflow contains two complementary work-streams:

### Work-Stream 1 — CO₂ Prediction & Manufacturer Benchmarking

- Develop 8 regression models (Neural Network, ElasticNet, SVR, Random Forest, etc.)
- Perform 20-fold cross-validation and hyperparameter tuning
- Conduct statistical testing (Shapiro–Wilk, t-test/Wilcoxon, Friedman, Nemenyi)
- Evaluate manufacturer over-/under-performance using prediction residuals
- Build an early-stage CO₂ predictor using only design specifications (no fuel data)

### Work-Stream 2 — Clustering & Market Category Classification

- Apply unsupervised clustering to derive emission-based vehicle categories
- Train a multi-input Autoencoder to learn vehicle embeddings
- Create five market segments (economy → luxury)
- Train a classification model to predict emission/market category from design features

The workflow is organized into several Jupyter Notebooks, each responsible for a specific stage of data preparation, modeling, or evaluation.

---

## 2. Data Description
- **Original dataset:** `CO2 Emissions_Canada.csv`  
- The dataset includes vehicle specifications such as engine size, transmission type, fuel type, and vehicle model.  
- **Target variable (regression tasks):** CO₂ emissions (g/km)

---

## 3. Notebook Structure

---

### Notebook 1 — Dataset Preparation
**Purpose:** Clean data, engineer features, and prepare datasets for all downstream models.

#### Main Tasks
- Remove rare vehicle types (e.g., natural-gas vehicles)
- Feature engineering:
- Transmission → manual flag + gear count
- Model string → wheelbase type, 4WD, FFV
- Energy density (MJ/100 km) from fuel consumption
- Categorical encoding (one-hot / K-fold target encoding) 
- Train/test split and dataset export 

#### Data Export:
- `Dataset1_train.csv`  
- `Dataset1_test.csv`  
- `Dataset2_train.csv`  
- `Dataset2_test.csv`  

> *Note: Standardization is not performed here; it is applied later when needed.*

---

### Notebook 2-1 — Neural Network Regression
**Purpose:** Develop neural network models for CO₂ emission prediction and identify the optimal architecture.

#### Main Tasks
- Design and experiment with different neural network architectures  
- Hyperparameter tuning (layers, units, activation functions, learning rate, batch size, etc.)  
- Select and save the best model  
- Apply K-means clustering as supplementary validation

#### Outputs
- Best neural network model  
- Validation and test results

---

### Notebook 2-2 — Predicting CO₂ Emissions Using Regression Models

**Purpose:** Build and compare traditional regression models.

#### Models Included
- Lasso Regression  
- Ridge Regression  
- Elastic Net Regression (GridSearchCV & W&B versions) 
- Support Vector Regression (SVR)  
- Decision Tree Regressor  
- Random Forest Regressor  

#### Main Tasks
- Grid search hyperparameter tuning
- Recursive Feature Elimination (for Random Forest)
- Box–Cox transformation where appropriate
- Model comparison via cross-validation
- Save best-performing model

---

### Notebook 2-3: Visual Benchmarking of Car Manufacturers

#### Purpose
This analysis aims to evaluate the performance of a machine learning model in predicting vehicle CO2 emissions. By comparing predicted values with actual measurements, it identifies how accurately the model performs across different vehicle manufacturers and highlights areas for potential improvement.

#### Metrics and Methods
- **Prediction Error**: The difference between the predicted and actual CO2 emissions for each vehicle.  
- **Mean Difference**: The average prediction error per manufacturer, indicating systematic bias.  
- **Total Difference**: The total prediction error per manufacturer, reflecting overall cumulative deviation.

#### Analysis Workflow
1. Load and integrate test data and model predictions into a single dataset.  
2. Calculate the prediction error for each vehicle.  
3. Aggregate errors by manufacturer, computing both mean and total differences.  
4. Compare manufacturers to identify variations in model performance and highlight areas needing improvement.

#### Key Findings
- The model exhibits varying prediction performance across different manufacturers; some brands show larger errors, suggesting the need for targeted optimization.  
- Mean difference helps detect systematic bias for specific manufacturers.  
- Total difference provides insight into overall cumulative prediction deviation, useful for model refinement.

#### Value
This analysis offers guidance for model improvement by identifying manufacturers where predictions are less accurate. It also lays the groundwork for more refined modeling of CO2 emissions data in future work.

---

### Notebook 3-1 — Unsupervised Clustering
**Purpose:** Discover structural patterns and emission-based categories.

#### Clustering Methods
- K-means  
- DBSCAN  
- Agglomerative hierarchical clustering

#### Evaluation Metrics
- Adjusted Rand Index (ARI)  
- Normalized Mutual Information (NMI)  
- Cosine Similarity  

> *Different clustering methods require different evaluation strategies.*

---

### Notebook 3-2 — Classification Model and ROC Analysis
**Purpose:** Implement a binary classification model for CO₂ emission level prediction.

#### Model
- Logistic Regression

#### Evaluation Metrics
- ROC curve  
- Confusion matrix  
- Recall

---

### Notebook 4 — Model Evaluation and Comparison
**Purpose:** Compare all candidate models to assess generalization performance and identify potential overfitting.

#### Candidate Models
- Optimal Neural Network  
- Optimal Lasso Regressor  
- Optimal Ridge Regressor  
- Optimal Elastic Net Regressor  
- Optimal SVR  
- Optimal Decision Tree Regressor  
- Optimal Random Forest Regressor  

#### Evaluation Metrics
- Mean Squared Error (MSE)  
- Mean Absolute Error (MAE)  
- Mean Absolute Percentage Error (MAPE)  
- R² Score (Coefficient of Determination)

---

## 4. Usage Instructions
1. Clone or download the project  
2. Launch Jupyter Notebook  
3. Execute all notebooks in sequence to reproduce results  

---
