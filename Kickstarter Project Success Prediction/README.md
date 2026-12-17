# Kickstarter Project Success Prediction

## Project Overview

This project uses Machine Learning techniques to predict whether a Kickstarter campaign will successfully reach its funding goal.

The main objective is to explore the dataset, prepare the data, train and compare different classification algorithms, and identify the model that provides the best predictive performance.

This project was developed using Python and Scikit-learn, with XGBoost used for the final optimized model.

## Dataset

The dataset contains information about **1,163 Kickstarter projects**, including features related to:

- Project category and type.
- Funding goal.
- Campaign duration.
- Number of images and videos.
- Project description and title length.
- Creator's previous projects.
- Social media information.

The target variable is `Funded`, which indicates whether a project reached its funding goal:

- `yes`: The project was successfully funded.
- `no`: The project did not reach its funding goal.

Some columns were removed during preprocessing because they were not suitable for model training or could introduce data leakage.

## Technologies and Libraries

The project was developed using:

- **Python**
- **Pandas** – Data manipulation and analysis.
- **NumPy** – Numerical operations.
- **Matplotlib** and **Seaborn** – Data visualization.
- **Scikit-learn** – Data preprocessing, model training and evaluation.
- **XGBoost** – Gradient boosting classification model.

## Project Workflow

The project follows these main steps:

1. **Introduction and Data Loading:** Importing the dataset and exploring its structure.
2. **Exploratory Data Analysis (EDA):** Studying feature distributions, relationships and patterns in the data.
3. **Data Preprocessing:** Removing unnecessary columns, separating features and target variables, and preparing numerical and categorical data.
4. **Model Development:** Training and comparing several classification algorithms using 5-fold stratified cross-validation.
5. **Hyperparameter Tuning:** Using GridSearchCV to optimize the XGBoost model.
6. **Model Evaluation:** Evaluating the optimized model on a separate test set using classification metrics and visualizations.
7. **Results and Conclusions:** Comparing model performance and summarizing the main findings.

## Machine Learning Models

The following classification algorithms were tested:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Naive Bayes
- Linear Discriminant Analysis (LDA)
- Quadratic Discriminant Analysis (QDA)
- Support Vector Machine (SVM)
- Random Forest
- Gradient Boosting
- Bagging
- Neural Network (MLP)
- XGBoost

The models were compared using three evaluation metrics:

- **Accuracy:** Measures the proportion of correct predictions.
- **F1-score:** Balances precision and recall.
- **ROC-AUC:** Measures the model's ability to distinguish between the two classes.

## Results

XGBoost achieved the best overall performance in the initial model comparison.

After hyperparameter tuning with GridSearchCV, the following configuration was selected:

| Hyperparameter | Best value |
|---|---:|
| n_estimators | 200 |
| max_depth | 3 |
| learning_rate | 0.01 |
| subsample | 0.8 |
| colsample_bytree | 0.8 |

### Final Model Performance

The optimized XGBoost model was evaluated on the test set and obtained the following results:

| Metric | Score |
|---|---:|
| Accuracy | **0.8711** |
| F1-score | **0.8432** |
| ROC-AUC | **0.9338** |

The confusion matrix showed that the model correctly classified:

- 183 projects that were not funded.
- 121 projects that were funded.

It also made 23 false positive predictions and 22 false negative predictions.

Overall, the model correctly classified 304 out of 349 projects in the test set.

## Key Findings

- Ensemble methods, especially XGBoost, Gradient Boosting and Random Forest, achieved the strongest results.
- Logistic Regression also performed well, showing that simpler models can be competitive.
- The Neural Network did not outperform the other models in this experiment.
- Hyperparameter tuning produced a small improvement in cross-validation ROC-AUC, from 0.9200 to 0.9210.
- The optimized XGBoost model achieved a ROC-AUC of 0.9338 on the test set.

These results suggest that Machine Learning can help identify patterns associated with Kickstarter campaign success.

## How to Run the Project

1. Clone this repository:

   ```bash
   git clone https://github.com/YOUR-USERNAME/kickstarter-success-prediction.git
   ```

2. Navigate to the project folder:

   ```bash
   cd kickstarter-success-prediction
   ```

3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter
   ```

4. Open the Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Run the notebook cells in order.

Make sure the `Kickstarter.csv` dataset is available in the location specified in the notebook.

## Conclusion

This project provided practical experience with the complete Machine Learning workflow, from exploratory data analysis and preprocessing to model comparison, hyperparameter tuning and final evaluation.

The optimized XGBoost model achieved an accuracy of 87.11% and a ROC-AUC of 0.9338 on the test set, making it the best-performing model in this experiment.

Although the results are promising, predictions are not always correct and the model is limited by the information available in the dataset.

## Author

**Rafael Molero Navarro**

Aspiring Data Scientist | Machine Learning Enthusiast

[GitHub](https://github.com/rafamolero)
