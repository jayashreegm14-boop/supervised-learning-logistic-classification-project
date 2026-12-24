
# 🎬 Netflix Content Type Prediction using Logistic Regression

## 📌 Project Overview
This project explores the Netflix titles dataset and uses Logistic Regression
to estimate whether a title is a *Movie (1)* or a *TV Show (0)* based on
its release year.

## ❓ Problem Statement
Can the release year of a Netflix title predict whether it is a Movie or a TV Show?

## 📊 Dataset
- 📁 File: netflix_titles.csv
- 🔢 8,807 titles and 12 columns
- 📅 Release years from 1925 to 2021 (median: 2017)
- 🧩 Some values are missing, for example in director, cast and country

## 🛠️ Tech Stack
- 🐍 Python
- 🐼 Pandas and NumPy
- 📈 Matplotlib
- 🤖 scikit-learn
- ☁️ Google Colab

## ⚙️ How It Works
1. 📥 Load the dataset with Pandas
2. 🔍 Explore it with describe(), tail(), columns and isnull()
3. 🔄 Encode type as Movie = 1 and TV Show = 0
4. 🎯 Use release_year as the input feature
5. 🧠 Fit a Logistic Regression model
6. 📏 Evaluate with accuracy and a classification report
7. 📉 Plot the sigmoid function

## 💡 My Learnings
- ✅ Exploring a dataset and checking for missing values
- ✅ Converting categories into binary labels
- ✅ How the sigmoid function turns a number into a probability
- ✅ Why accuracy should be read along with precision and recall

## 🌍 Real-World Use Cases
The same classification approach can be applied to:
- 📧 Spam detection
- 🏦 Loan approval prediction
- 👥 Customer churn prediction

## ⚠️ Limitations
- Only one feature (release_year) is used
- Accuracy is measured on the training data
- Movies outnumber TV Shows, so accuracy alone can be misleading

## 🚀 Future Improvements
- Add features such as rating, country and listed_in
- Use a train-test split
- Handle class imbalance
