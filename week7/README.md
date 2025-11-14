# Week 7 - Natural Language Processing and Text Vectorization

## 📌 Topics Covered

- **Text Vectorization**
  - CountVectorizer for word frequency analysis
  - TF-IDF (Term Frequency-Inverse Document Frequency)
  - Feature extraction from text

- **Scikit-learn Text Processing**
  - Feature extraction with `sklearn.feature_extraction.text`
  - Creating document-term matrices
  - Understanding vocabulary in text data

- **NLP for Finance**
  - Analyzing financial headlines
  - Extracting keywords from company descriptions
  - Comparing vocabulary across companies
  - Identifying key terms in business documents

- **TF-IDF Analysis**
  - Understanding term importance
  - Stop words removal
  - Identifying distinctive vocabulary
  - Comparing text documents

- **Comparative Text Analysis**
  - Analyzing competing companies (Ford vs Tesla)
  - Finding unique and common terms
  - Understanding market narratives through text

## 🎯 Key Exercises

1. **Financial Vectors Exercise** - Vectorize Apple and Google news headlines using CountVectorizer
2. **TF-IDF Analysis** - Extract key terms from company 10-K descriptions (Tech, Banking, Energy)
3. **Automotive Rivals Capstone** - Compare Ford and Tesla news coverage vocabulary

## 💡 NLP Concepts

- **CountVectorizer** - Creates word count matrices from text
- **TF-IDF** - Identifies important words by measuring:
  - Term Frequency: How often a word appears in a document
  - Inverse Document Frequency: How unique/rare the word is across documents
- **Stop Words** - Common words (the, is, and) filtered out for better analysis
- **Vocabulary** - Unique words extracted from text corpus

## 📊 Analysis Examples

### Company TF-IDF Keywords:
- **Tech Giant**: mobile, digital, devices, software
- **Big Bank**: financial, banking, investment, services
- **Energy Corp**: energy, oil, gas, exploration

### Ford vs Tesla Analysis:
- **Common Terms**: EV, stock, production, sales
- **Ford-Specific**: F-150, UAW, truck, Mustang, labor
- **Tesla-Specific**: Cybertruck, Musk, FSD, Giga, AI

## 📊 Skills Developed

- Text preprocessing and vectorization
- Using CountVectorizer and TfidfVectorizer
- Extracting meaningful features from text
- Comparing documents using NLP techniques
- Understanding company narratives through text analysis
- Identifying key terms and topics
- Practical application of NLP to financial text
- Comparative analysis of competing companies
