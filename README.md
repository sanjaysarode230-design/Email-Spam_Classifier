# Email Spam Classifier

A machine learning project that classifies email and SMS messages as **Spam** or **Not Spam** using Natural Language Processing (NLP) and Multinomial Naive Bayes.

## Project Overview

This project demonstrates a complete basic text-classification workflow, from data preprocessing and feature extraction to model training and deployment through Streamlit.

## Technologies Used

- Python
- Pandas and NumPy
- NLTK
- Scikit-learn
- TF-IDF Vectorization
- Multinomial Naive Bayes
- Streamlit
- Jupyter Notebook

## Machine Learning Workflow

1. Load and explore the email dataset.
2. Clean and preprocess text.
3. Extract numerical features using TF-IDF.
4. Train a Multinomial Naive Bayes classifier.
5. Evaluate model performance.
6. Save the trained model and vectorizer using Pickle.
7. Build an interactive Streamlit application for predictions.

## Project Structure

```text
Email-Spam-Classifier/
├── app.py
├── Email_Spam_Detection.ipynb
├── model.pkl
├── vectorizer.pkl
├── requirements.txt
├── .gitignore
└── README.md
```

## Run Locally

Clone the repository:

```bash
git clone https://github.com/sanjaysarode230-design/Email-Spam_Classifier.git
cd Email-Spam_Classifier
```

Create and activate a virtual environment:

```bash
python -m venv venv
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the application:

```bash
streamlit run app.py
```

## Model

The project uses a Multinomial Naive Bayes classifier with TF-IDF-based text features to predict whether a message is spam or not spam.

## Author

GitHub: [sanjaysarode230-design](https://github.com/sanjaysarode230-design)
