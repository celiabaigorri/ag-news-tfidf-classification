# ag-news-tfidf-classification
Supervised NLP text classification pipeline using TF-IDF vectorization and Logistic Regression on the AG News. Evaluation with classification metrics and confusion matrix. dataset. 

This project implements a complete Natural Language Processing (NLP) pipeline for supervised news classification using the AG News dataset.

The workflow includes:

- Text preprocessing with SpaCy
- TF-IDF vectorization
- Logistic Regression classifier
- Classification report
- Confusion matrix

Dataset: AG News

Classes:

- World
- Sports
- Business
- Sci/Tech

Model:

- Logistic Regression

Vectorizer:

- TF-IDF
- max_features = 5000
- ngram_range = (1,2)

Results:

Accuracy: 0.89

Requirements:

pandas
numpy
scikit-learn
spacy
matplotlib
seaborn
