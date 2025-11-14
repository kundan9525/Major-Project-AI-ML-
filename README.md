# Spam Email Classifier (Small Dataset Version)

This project demonstrates a simple Spam Email Classifier using NLP and Text Classification with a small sample dataset.

## How to Run
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Run the classifier:
   ```bash
   python spam_classifier.py
   ```
3. The script will:
   - Train on the small dataset (`spam_small.csv`)
   - Print accuracy and classification report
   - Test on one new example message

## Dataset
The small dataset (spam_small.csv) contains sample spam and ham messages for quick testing.

## Model Used
- TF-IDF Vectorizer for feature extraction
- Multinomial Naive Bayes for classification