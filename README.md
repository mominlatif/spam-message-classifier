# 📩 Spam Message Classifier

This project is a **basic spam message classifier** built using Python and machine learning. It can detect whether a given SMS message is **Spam** or **Not Spam (Ham)** using natural language processing and classification techniques.

## 🧠 Objective

The main goal of this project is to practice and demonstrate:
- Text preprocessing
- Feature extraction using TF-IDF
- Model training and evaluation using real-world datasets
- Spam detection using a supervised learning approach

---

## 🛠️ Tech Stack

- **Python**
- **pandas**
- **scikit-learn**
- **nltk**
- **matplotlib / seaborn** (optional for visualization)
- **joblib** (optional for saving the model)

---

## 📂 Dataset

- Dataset used: [SMS Spam Collection Dataset (UCI)](https://archive.ics.uci.edu/ml/datasets/SMS+Spam+Collection)
- Contains labeled SMS messages as `ham` (not spam) or `spam`.

---

## ⚙️ Features

- Preprocesses SMS messages (lowercasing, removing punctuation, stopwords, etc.)
- Converts text into numerical features using `TfidfVectorizer`
- Splits data into training and test sets
- Trains a classifier using **Multinomial Naive Bayes**
- Predicts labels and calculates **accuracy**
- Displays confusion matrix and test results

---

## 🖥️ Example Output

```plaintext
Message: "Congratulations! You've won a $1,000 gift card. Click now!"
Prediction: Spam

Message: "Hey, what time is the meeting today?"
Prediction: Not Spam

Test Accuracy: 94.5%
