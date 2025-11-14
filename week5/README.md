# Week 5 - Web Scraping Financial Data

## 📌 Topics Covered

- **Web Scraping Fundamentals**
  - HTTP requests with `requests` library
  - HTML parsing with BeautifulSoup
  - Working with static HTML tables

- **BeautifulSoup Methods**
  - `find()` and `find_all()` for element selection
  - CSS selectors with `select()`
  - Extracting text from HTML elements
  - Handling table structures

- **Data Extraction**
  - Scraping tabular data from websites
  - Extracting specific columns
  - Cleaning scraped data

- **User-Agent Headers**
  - Mimicking browser requests
  - Avoiding scraping blocks
  - Ethical web scraping practices

- **Pagination**
  - Scraping multiple pages
  - Loop-based data collection
  - Combining data from multiple sources

## 🎯 Key Exercises

1. **S&P 500 Company Scraper** - Extract S&P 500 company list from Wikipedia
2. **Dow Jones Industrial Average Scraper** - Scrape DJIA components and metadata
3. **Optional Pagination Challenge** - Implement multi-page scraping

## 🌐 Websites Scraped

- **Wikipedia - S&P 500**: List of companies with Symbol, Name, and Sector
- **Wikipedia - DJIA**: Company information including exchange, symbol, industry, and date added

## 📊 Output Files

- `sp500_companies.csv` - S&P 500 company data (503 companies)
- `dow_jones_companies.csv` - Dow Jones Industrial Average companies (30 companies)

## 💡 Best Practices Learned

- Always include User-Agent headers to mimic browser requests
- Use appropriate timeout values for requests
- Handle exceptions with `raise_for_status()`
- Clean and validate scraped data
- Respect website terms of service
- Save data to CSV for future analysis

## 📊 Skills Developed

- Web scraping with requests and BeautifulSoup
- HTML table extraction
- Data cleaning and transformation
- Working with Wikipedia's table structures
- Automating data collection from web sources
- Building datasets for financial analysis
