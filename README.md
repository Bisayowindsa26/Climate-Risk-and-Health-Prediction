 # Climate-Risk-and-Health-Prediction
A Machine Learning project that predicts climate-sensitive health risks using environmental, geographical, and demographic data. It applies data analysis, feature engineering, and classification algorithms to identify health vulnerabilities and support climate risk assessment and public health planning.

Summary of Findings
Age emerged as the most influential predictor of climate sensitivity.
Children aged 0–5 recorded a climate sensitivity rate of 83.60%.
The age-only model achieved an F1-score of 78.03%.
Excluding age resulted in a substantial performance reduction, with an F1-score of 61.48%.
The full model achieved the highest F1-score of 79.19%.
The optimised Random Forest achieved a cross-validation F1-score of approximately 80.55%.
The findings suggest substantial age dependency in the target variable, requiring further investigation into how climate sensitivity labels were originally generated.
 
Approach

The Climate Risk and Health Prediction Analysis (CRHPA) project followed a structured machine learning workflow to investigate factors associated with climate sensitivity.

The following steps were undertaken:

Data Understanding: Examined the training and testing datasets, including their dimensions, features, data types, and target variable.

Data Cleaning: Inspected missing values, duplicate records, inconsistent data types, and irrelevant columns to improve data quality.

Exploratory Data Analysis: Investigated the distributions and relationships between demographic, climatic, and geographical variables. Particular attention was given to age and its relationship with climate sensitivity.

Feature Engineering: Selected relevant features and excluded identifiers and other unsuitable variables that could introduce noise or unnecessary complexity.

Data Preprocessing: Applied appropriate encoding techniques to categorical variables and standardisation to numerical features.

Model Development: Developed and compared multiple classification algorithms, including Logistic Regression, Decision Tree, Random Forest, Gradient Boosting, and Support Vector Machine.

Model Optimisation: Applied GridSearchCV to identify suitable Random Forest hyperparameters and used cross-validation to assess model stability and reduce overfitting risks.

Model Evaluation: Evaluated the models using accuracy, precision, recall, F1-score, ROC-AUC, and confusion matrices.

Feature Importance Analysis: Examined the contribution of individual features to the model's predictions to identify the most influential factors.

Age Dependency Investigation: Conducted additional statistical and machine learning experiments to determine how strongly age influenced the prediction of climate sensitivity.
