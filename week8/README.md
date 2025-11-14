# Week 8 - Sentiment Analysis with TextBlob

## 📌 Topics Covered

- **TextBlob Library**
  - Creating TextBlob objects
  - Text tokenization
  - Part-of-speech tagging
  - Noun phrase extraction

- **Sentiment Analysis**
  - Polarity scores (-1 to +1)
  - Sentiment classification (positive, negative, neutral)
  - Analyzing financial news headlines
  - Company-specific sentiment tracking

- **Natural Language Processing**
  - Word tokenization
  - POS (Part-of-Speech) tagging
  - Noun phrase extraction
  - Text analysis for financial documents

- **Yahoo Finance Integration**
  - Using `yfinance` to fetch company news
  - Extracting headlines from financial data
  - Automated news collection

- **Comparative Sentiment Analysis**
  - Analyzing multiple companies
  - Sentiment visualization
  - Statistical summary of sentiments
  - Creating sentiment reports

- **Data Export and Reporting**
  - Saving results to CSV
  - Generating markdown reports
  - Creating summary statistics tables

## 🎯 Key Exercises

1. **TextBlob Demo** - Explore SEC filing text analysis (tokenization, POS tagging, noun phrases)
2. **Financial News Sentiment** - Analyze Apple and Google headlines for sentiment
3. **Multi-Company Analysis** - Compare sentiment across MRNA and PFE (pharmaceutical companies)
4. **Comprehensive Sentiment Report** - Create visualizations and statistical summaries

## 💡 Sentiment Analysis Concepts

- **Polarity Score**:
  - Range: -1.0 (most negative) to +1.0 (most positive)
  - 0 = neutral sentiment
  
- **Sentiment Classification**:
  - Positive: polarity > 0.1
  - Negative: polarity < -0.1
  - Neutral: -0.1 ≤ polarity ≤ 0.1

- **Applications**:
  - Stock sentiment analysis
  - News impact assessment
  - Market perception tracking
  - Investment decision support

## 📊 Analysis Outputs

- `sentiment_analysis_results.csv` - Detailed sentiment scores for all companies
- `sentiment_analysis_report.md` - Markdown summary with statistics and insights

## 📈 Companies Analyzed

- **AAPL** - Apple Inc.
- **GOOGL** - Google (Alphabet)
- **MRNA** - Moderna
- **PFE** - Pfizer

## 🎨 Visualizations

- Bar charts comparing average sentiment across companies
- Color-coded sentiment visualization (green=positive, red=negative)
- Statistical summary tables
- Sentiment category distribution

## 📊 Skills Developed

- Using TextBlob for NLP tasks
- Performing sentiment analysis on financial text
- Integrating yfinance for news data
- Creating comprehensive sentiment reports
- Visualizing sentiment data with matplotlib
- Generating automated analysis reports
- Understanding market sentiment through text analysis
- Building practical tools for financial decision-making
