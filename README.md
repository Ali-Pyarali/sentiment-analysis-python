# Dataset Access

Due to GitHub’s 25MB file size limit, the dataset is stored externally.

**Download the dataset here:**  
https://drive.google.com/file/d/1Szi3oSBlhHaAHigxs-ImzRVm6cxUNaFz/view?usp=sharing


# Sentiment Analysis on ChatGPT User Reviews

This project applies Natural Language Processing (NLP) techniques to analyze user sentiment on the ChatGPT Android app. The goal is to identify trends, key strengths, and potential areas for improvement by classifying user reviews as Positive, Negative, or Neutral and extracting the most frequently mentioned words in each category.

## Project Overview

- **Objective**: Perform sentiment analysis to understand user feedback patterns, using NLP to categorize sentiment and extract insights for potential chatbot improvement.
- **Dataset**: User reviews dataset from the ChatGPT Android app.
- **Techniques Used**:
  - Text cleaning and preprocessing
  - Tokenization with `TreebankWordTokenizer` (for stability without `punkt`)
  - Sentiment analysis using NLTK's `SentimentIntensityAnalyzer`
  - Word frequency analysis
  - Data visualization with `matplotlib` and `seaborn`

## Key Steps

Load and clean the dataset for analysis.  
Apply sentiment analysis and classify reviews as Positive, Neutral, or Negative.  
Extract and visualize the top 20 most frequent words for positive and negative reviews.  
Generate clear, actionable insights on user sentiment distribution.

## Technologies Used

- Python
- pandas, numpy
- nltk
- matplotlib, seaborn
- Counter

## Results

- Visualizations of sentiment distribution across reviews.
- Word frequency plots for top positive and negative keywords.
- Insights into user satisfaction patterns with clear interpretation.

## Insights

- Users often appreciate the chatbot’s helpfulness, speed, and ease of use.
- Common negative sentiments relate to occasional inaccuracies and app stability.
- Frequent keywords and sentiment trends can guide chatbot feature improvement.

## Future Improvements  
- Expand to multi-language review analysis.  
- Build an interactive dashboard for real-time review monitoring. 