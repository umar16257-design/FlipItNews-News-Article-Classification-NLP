# FlipItNews – News Article Classification Using NLP

## Project Overview

This project focuses on automating news article classification
using Natural Language Processing (NLP) and machine learning.

The objective is to classify news articles into predefined categories
to improve content organisation, automate article tagging and
support personalised news recommendations.

## Dataset

- Original Articles – 2,225
- Articles After Duplicate Removal – 2,126
- Training Samples – 1,594
- Testing Samples – 532
- Target Categories – 5
- TF-IDF Features – 22,093

### News Categories

- Business
- Entertainment
- Politics
- Sports
- Technology

## Tools & Technologies

- Python, Pandas, NumPy
- Matplotlib, Seaborn
- NLTK
- Scikit-learn
- Regular Expressions (Regex)
- Jupyter Notebook

## Project Workflow

- Exploratory Data Analysis (EDA)
- Data cleaning and duplicate removal
- Text normalisation and tokenisation
- Stopword removal and lemmatisation
- Target label encoding
- Text vectorisation using TF-IDF
- Stratified train-test splitting
- Model training and performance evaluation
- Confusion matrix and classification report analysis

## Machine Learning Models

- Multinomial Naive Bayes
- Decision Tree Classifier
- K-Nearest Neighbours (KNN)
- Random Forest Classifier

## Model Performance

Models were evaluated using a stratified 75:25 train-test split.

| Model | Accuracy | Precision | Recall | F1-Score |
|-------|----------|-----------|--------|----------|
| Naive Bayes | 96.99% | 97.01% | 96.99% | 96.99% |
| Random Forest | 96.43% | 96.58% | 96.43% | 96.45% |
| Decision Tree | 82.71% | 82.83% | 82.71% | 82.71% |
| KNN | 61.47% | 79.25% | 61.47% | 62.31% |

**Best Performing Model – Multinomial Naive Bayes**

## Key Findings

- Naive Bayes achieved the highest classification accuracy
  of 96.99%.
- Random Forest achieved competitive performance with 96.43%
  accuracy.
- Naive Bayes achieved 100% precision and 99% recall for
  the Sports category, rounded to two decimal places.
- KNN exhibited the lowest classification performance.
- TF-IDF combined with Naive Bayes proved effective for
  multiclass text classification.

## Business Recommendations

- Automate news article categorisation and content tagging.
- Improve content discovery through category-based filtering.
- Support personalised news feeds using classified articles.
- Reduce manual effort associated with editorial categorisation.

## Key Learnings

- Natural Language Processing and text preprocessing
- Tokenisation, stopword removal and lemmatisation
- TF-IDF and Bag-of-Words representations
- High-dimensional sparse data handling
- Multiclass classification and model evaluation

## Author

**Umar Reyaz**

[LinkedIn](https://www.linkedin.com/in/umar-reyaz-55a164272/) |
[GitHub](https://github.com/umar16257-design)
