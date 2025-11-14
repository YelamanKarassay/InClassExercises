# Week 6 - Advanced Web Scraping and Regression Analysis

## 📌 Topics Covered

- **Advanced Web Scraping**
  - Multi-page pagination scraping
  - Combining data from multiple pages
  - Text extraction from quotes websites

- **Financial Data APIs**
  - Using `yfinance` library
  - Downloading historical price data
  - Working with financial tickers
  - Auto-adjusted price data

- **Linear Regression Analysis**
  - Scikit-learn's LinearRegression
  - Calculating Beta (β) for assets
  - Understanding market correlation
  - Risk metrics calculation

- **Data Visualization**
  - Matplotlib plotting
  - Seaborn statistical plots
  - Scatter plots with regression lines
  - Financial data visualization

- **Statistical Analysis**
  - Returns calculation
  - Correlation analysis
  - Beta coefficient interpretation
  - Market risk assessment

## 🎯 Key Exercises

1. **Web Scraping with Pagination** - Scrape quotes from multiple pages
2. **Gold vs Market Analysis (Part 1)** - Download and prepare gold futures and S&P 500 data
3. **Gold vs Market Analysis (Part 2)** - Calculate Beta and analyze correlation

## 📊 Data Sources

- **Quotes to Scrape** - Practice website for web scraping
- **YFinance Tickers:**
  - `GC=F` - Gold Futures
  - `^GSPC` - S&P 500 Index

## 💡 Financial Concepts

- **Beta (β)** - Measure of asset volatility relative to the market
  - β > 1: More volatile than market
  - β = 1: Moves with market
  - β < 1: Less volatile than market
  
- **Returns Calculation** - Percentage change in asset prices
- **Correlation** - Relationship between asset movements
- **Market Benchmark** - S&P 500 as market proxy

## 📈 Analysis Files

- `quotes_page3.csv` - Quotes from page 3
- `quotes_pages_1_to_3.csv` - Combined quotes from pages 1-3
- `gold_vs_market.csv` - 5 years of gold and S&P 500 data

## 📊 Skills Developed

- Implementing pagination in web scrapers
- Using financial data APIs (yfinance)
- Performing linear regression analysis
- Calculating Beta for risk assessment
- Visualizing financial relationships
- Understanding market correlation
- Interpreting statistical metrics for investment decisions
