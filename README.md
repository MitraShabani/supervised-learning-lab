ECHO is on.
# simple-ml-projects

end-to-end machine learning mini-projects built to practice and demonstrate fundamental concepts in Regression and Classification

# Salary Regression

Goal: Predict a person’s salary based on features such as experience, education, and job role.

    . Data cleaning and preprocessing (handling missing values, encoding categorical features)

    . Feature scaling with StandardScaler

    . Model training with Linear Regression and Ridge Regression

    . Model evaluation using MAE, RMSE, and R² metrics

    . Visualization of residuals and feature effects

# Spam Classifier

Goal: Detect whether an email or message is spam or not spam using text processing and classification.

    . Text preprocessing with TF-IDF vectorization

    . Data splitting and label encoding

    . Training models like Logistic Regression and Naive Bayes

    . Evaluation with Accuracy, Precision, Recall, and F1-score

    . Visualization with confusion matrix

### How to run
```bash
pip install -r requirements.txt

# Spam
python spam-classifier/spam-notebook.ipynb

# Salary
python salary-regression/salary-notebook.ipynb
