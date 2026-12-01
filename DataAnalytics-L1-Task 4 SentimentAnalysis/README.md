# Sentiment Analysis

## Project Overview

This project focuses on classifying airline-related tweets into three sentiment categories: Positive, Negative, and Neutral using Natural Language Processing (NLP) and Machine Learning.

The objective is to understand customer opinions and analyse public feedback about airline services.

## Dataset Information

- Dataset: Twitter US Airline Sentiment
- File: `Tweets.csv`
- Source: Kaggle
- Sentiment Classes: Positive, Negative, Neutral
- Original dataset contains 14,640 tweets.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Matplotlib
- Seaborn
- WordCloud
- Jupyter Notebook

## Project Workflow

### 1. Data Loading and Exploration
- Loaded the Twitter airline sentiment dataset.
- Inspected dataset structure and columns.
- Analysed positive, negative, and neutral sentiment distribution.
- Visualized sentiment distribution using a bar chart.

### 2. Text Preprocessing
- Converted text into lowercase.
- Removed URLs and user mentions.
- Removed punctuation and special characters.
- Removed stopwords while preserving negation words.
- Applied tokenization.

### 3. Feature Extraction

Used TF-IDF (Term Frequency-Inverse Document Frequency) to convert text into numerical features suitable for machine learning models.

### 4. Model Training

Trained two classification algorithms:

- Multinomial Naive Bayes
- Logistic Regression

The dataset was divided into 80% training data and 20% testing data.

### 5. Model Evaluation

Evaluated both models using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

### 6. Data Visualization

Created:
- Sentiment distribution bar chart.
- Positive sentiment WordCloud.
- Negative sentiment WordCloud.
- Neutral sentiment WordCloud.

### 7. Error Analysis

Analysed five incorrectly classified tweets using Logistic Regression to understand model limitations.

## Model Performance

| Evaluation Metric | Naive Bayes | Logistic Regression |
|---|---:|---:|
| Accuracy | 73.82% | 75.41% |
| Precision | 76.35% | 69.40% |
| Recall | 55.36% | 72.79% |
| F1-score | 59.29% | 70.74% |

### Best Performing Model

Logistic Regression performed better overall, achieving 75.41% accuracy and a 70.74% F1-score.

It provided better recall and a more balanced performance across sentiment categories.

## Real-World Applications

- Analysing airline customer feedback.
- Identifying customer complaints.
- Monitoring customer satisfaction.
- Understanding public opinion on social media.
- Improving airline services based on customer feedback.

## Project Structure

```text
DataAnalytics-L1-SentimentAnalysis/
│
├── Sentiment_Analysis.ipynb
├── README.md
│
└── dataset/
    └── Tweets.csv
```

## Conclusion

This project demonstrates how Natural Language Processing and Machine Learning can classify customer feedback into positive, negative, and neutral sentiments.

The comparison of two classification algorithms showed that Logistic Regression achieved better overall performance than Naive Bayes on the test dataset.

The project provides practical experience in text preprocessing, feature extraction, machine learning classification, model evaluation, and sentiment visualization.

## Dataset Source

Kaggle – Twitter US Airline Sentiment Dataset.
