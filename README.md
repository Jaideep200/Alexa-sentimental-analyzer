🗣️ Alexa Review Sentiment Analysis

An end-to-end NLP and Machine Learning web application that classifies Amazon Alexa product reviews as Positive or Negative in real time.
Built with Python, Scikit-learn, NLTK, and Streamlit, this project demonstrates the complete ML pipeline from text preprocessing to deployment.

📌 Project Overview

Customer reviews play a crucial role in product evaluation. This project analyzes textual reviews of Amazon Alexa products and predicts sentiment using Natural Language Processing (NLP) techniques and a Logistic Regression classifier.

The application provides:

Real-time sentiment prediction

Confidence scores for predictions

A clean and interactive web interface

⚙️ How It Works

User Input
The user enters a product review through the Streamlit web interface.

Text Preprocessing

Removal of non-alphabetic characters (Regex)

Conversion to lowercase

Stopword removal using NLTK

Stemming using Porter Stemmer

Feature Extraction

Text is transformed into numerical features using
CountVectorizer (Bag of Words, max_features = 2500)

Model Training

Logistic Regression classifier

Trained on a balanced dataset of 200 Amazon Alexa reviews

100 Positive

100 Negative

Prediction & Visualization

Sentiment classification (Positive / Negative)

Probability scores displayed

Visual sentiment gauge for easy interpretation

🚀 Features

End-to-end NLP pipeline

Balanced dataset to reduce bias

Real-time sentiment prediction

Probability-based confidence metrics

Streamlit-powered interactive UI

Cached ML model for improved performance

🛠️ Tech Stack

Python

Streamlit

Scikit-learn

Logistic Regression

CountVectorizer

NLTK

Stopwords

Porter Stemmer

Pandas

NumPy

📂 Project Structure
├── app.py                     # Streamlit application
├── sentiment_analysis.ipynb   # Data exploration & experimentation
├── amazon_alexa.tsv           # Dataset
├── README.md                  # Project documentation

▶️ Run Locally
1️⃣ Clone the Repository
git clone https://github.com/your-username/alexa-sentiment-analysis.git
cd alexa-sentiment-analysis

2️⃣ Install Dependencies
pip install -r requirements.txt

3️⃣ Run the Application
streamlit run app.py

📊 Sample Output

Sentiment: Positive / Negative

Confidence Score: Probability of prediction

Visualization: Sentiment progress bar

🎯 Learning Outcomes

Hands-on experience with NLP preprocessing

Understanding of text vectorization techniques

Training and evaluating classification models

Deploying ML models using Streamlit

Building interactive ML applications

🔮 Future Improvements

Use a larger real-world dataset

Add neutral sentiment classification

Deploy using Docker / Cloud platforms

Replace Bag of Words with TF-IDF or Word Embeddings

Save and load trained models using .pkl files

👤 Author
Jaideep Singh
B.Tech Computer Science Student
Interested in Machine Learning, Cloud & DevOps
