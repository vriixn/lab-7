# lab-7
Logistic Regression Project – Advertising Dataset

This project uses a fake advertising dataset to predict whether a user will click on an advertisement based on user behavior and demographic features.

The dataset includes the following features:

Daily Time Spent on Site
Age
Area Income
Daily Internet Usage
Ad Topic Line
City
Country
Male
Timestamp
Clicked on Ad (target variable)
Project Steps :
1. Exploratory Data Analysis (EDA)
Checked dataset structure using info() and describe()
Visualized data distributions using histograms and jointplots
Explored relationships between variables using pairplots with hue based on Clicked on Ad
2. Data Preprocessing
Selected relevant numerical features for training
Defined feature matrix (X) and target variable (y)
3. Train-Test Split
Split data into training (70%) and testing (30%) sets using train_test_split
4. Model Training
Applied Logistic Regression model using scikit-learn
Trained the model on the training dataset
5. Predictions and Evaluation
Predicted results on the test data
Evaluated model performance using:
Classification Report (precision, recall, f1-score)
Confusion Matrix
