# SMS Spam Classifier using NLP and Machine Learning

This project is an SMS/Email Spam Classifier built using Natural Language Processing (NLP), Machine Learning, and Streamlit.  
The model classifies messages as **Spam** or **Not Spam** based on the text entered by the user.

---

## Features

- Text preprocessing using NLP
- Stopword removal
- Stemming using Porter Stemmer
- TF-IDF Vectorization
- Machine Learning classification using Multinomial Naive Bayes
- Interactive Streamlit web application
- Spam prediction in real time

---

## Technologies Used

- Python
- Pandas
- NumPy
- NLTK
- Scikit-learn
- Streamlit
- Pickle

---

## Project Structure

```bash
SMS_Spam_Classifier_NLP/
│
├── DATA/
│   └── spam.csv
│
├── Notebook/
│   └── SMS_Spam_Classifier.ipynb
│
├── app.py
├── main.py
├── model.pkl
├── vectorizer.pkl
├── README.md
└── .gitignore
```

NLP Preprocessing Steps
The following preprocessing techniques are used:
Lowercase conversion
Tokenization
Removal of special characters
Stopword removal
Stemming

Machine Learning Model
Algorithm Used:
Multinomial Naive Bayes
Vectorization Technique:
TF-IDF Vectorizer


## Working of the Application
User enters a message
Text preprocessing is applied
Message is transformed using TF-IDF
Trained model predicts:
Spam
Not Spam

## Conclusion
This project demonstrates the practical implementation of NLP and Machine Learning for spam detection. It showcases how text preprocessing, feature extraction, and classification algorithms can be combined to build a real-world intelligent application.

## Author
Vedant Uplap

