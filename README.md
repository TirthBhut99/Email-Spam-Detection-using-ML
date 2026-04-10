# Email Spam Detection Using Machine Learning

## 📖 Overview
Email communication is a prime target for cyber threats such as spam, phishing, and malware distribution. This project introduces a machine learning-based framework to automate the detection of spam emails. By processing raw text data through an advanced Natural Language Processing (NLP) pipeline and utilizing classification algorithms, the system accurately filters out malicious emails, ensuring a secure and clean inbox.

## ✨ Key Features
* **Advanced Text Preprocessing**: Includes cleaning text noise, removing special characters/URLs/HTML tags, tokenization, stop-word removal, and stemming.
* **Robust Feature Extraction**: Utilizes Term Frequency-Inverse Document Frequency (TF-IDF) to convert textual data into meaningful numerical matrices.
* **High-Accuracy Classification**: Implements a hybrid model utilizing Support Vector Machines (SVM) with Calibration.
* **Scalability**: Trained and tested on a massive, diverse Kaggle dataset containing over 190,000 email records to capture a wide variance in vocabulary and prevent model overfitting.
* **Confidence Scoring**: Generates probability-based outputs to provide confidence scores for each prediction.

## 🛠️ Tech Stack & Methodologies
* **Languages**: Python.
* **Data Handling**: Pandas (for merging disparate CSV datasets into unified DataFrames).
* **NLP Techniques**: TF-IDF, Tokenization, Stemming, Lemmatization.
* **Machine Learning Algorithms**: Support Vector Machine (SVM) (Primary), Naive Bayes, Random Forest, Logistic Regression.

## 📊 Dataset
The model is trained on a publicly available, aggregated dataset sourced from **Kaggle**.
* **Size**: Over 190,000 rows.
* **Structure**: Each record consists of two primary attributes: 
  * `Message`: Raw, unstructured string of the email text.
  * `Label`: Categorical variable classifying the email as Ham (0) or Spam (1).

## 🚀 System Workflow
1. **Data Acquisition**: Loading raw CSV data and handling complex encoding issues like UTF-8 and Latin-1.
2. **Preprocessing**: Cleaning text noise, converting to lowercase, tokenization, and stemming to reduce words to their root forms.
3. **Feature Engineering**: Transforming cleaned text tokens into mathematical weights using TF-IDF.
4. **Model Training & Evaluation**: Training ML models and assessing them using standard metrics such as accuracy, precision, recall, and F1-score.
5. **Prediction**: Outputting a binary decision indicating whether the unseen email is "Phishing/Spam" or "Safe".

## 🏆 Results
The primary model—a **Support Vector Machine (SVM) with Calibration**—achieved an impressive accuracy of **98.27%**. It demonstrated a superior balance of precision and recall, successfully minimizing both false positive and false negative rates. 
