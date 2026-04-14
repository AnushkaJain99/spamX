# 📧 spamX - Email/SMS Spam Classifier 🚀

A Machine Learning web application that classifies messages as **Spam** or **Not Spam** using Natural Language Processing (NLP) and an interactive interface.

---

## 🔴 Live Demo

👉 [Click here to use the app](https://anushkajain99-spamx-app-hv7zm4.streamlit.app/)

---

## 🔍 Overview

This project uses text preprocessing, TF-IDF vectorization, and a trained machine learning model to detect spam messages with high accuracy.  
Users can enter any message and instantly get predictions.

---

## 🛠️ Tech Stack

- Python  
- Scikit-learn  
- Pandas & NumPy  
- NLTK  
- Streamlit  

---

## ⚙️ Features

- Real-time spam detection  
- NLP-based text preprocessing  
- TF-IDF vectorization with n-grams  
- Multinomial Naive Bayes model  
- Simple and interactive UI  

---

## 🧠 Model Details

- Algorithm: Multinomial Naive Bayes  
- Vectorizer: TF-IDF (max_features=5000, ngram_range=(1,2))  
- Accuracy: ~97–98%  
- Precision: ~95%  

---

## 📂 Project Structure

SpamShield/
│── app.py
│── model.pkl
│── vectorizer.pkl
│── requirements.txt
│── README.md


## 🚀 How to Run Locally

### 1. Clone the repository
git clone https://github.com/your-username/spamX.git
cd spamX

### 2. Install dependencies
pip install -r requirements.txt

### 3. Run the app
streamlit run app.py


---

## 💡 Usage

1. Enter a message  
2. Click **Predict**  
3. Get result:
   - 📛 Spam  
   - ✅ Not Spam  

---

## 🧪 Example Inputs

**Spam:**
- Act now! Limited time offer  
- You won a free iPhone, click here  

**Not Spam:**
- Let’s meet tomorrow  
- Send me the notes  

---

## 📈 Future Improvements

- Improve dataset quality  
- Try advanced ML models (Logistic Regression, SVM)  
- Add email classification  
- Enhance UI  

---






















