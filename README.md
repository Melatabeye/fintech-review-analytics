# 📊 Fintech Customer Experience Analytics (Ethiopian Banks)

## Project Overview
This project analyzes Google Play Store reviews for three Ethiopian mobile banking apps:
- Commercial Bank of Ethiopia (CBE)
- Bank of Abyssinia (BOA)
- Dashen Bank

The goal is to extract insights from user feedback to improve mobile banking experience, customer satisfaction, and app performance.

---

## 🧠 Objective
To transform raw customer reviews into actionable business insights using:
- Web scraping
- NLP sentiment analysis
- Theme extraction
- Data visualization

---

## 📂 Dataset
- Total reviews: ~1500
- Source: Google Play Store
- Fields:
  - review text
  - rating (1–5)
  - bank name
  - date
  - source

---

## ⚙️ Methodology

### 1. Data Collection
Reviews were scraped using `google-play-scraper` for three Ethiopian banking apps.

### 2. Sentiment Analysis
A pretrained transformer model (DistilBERT) was used to classify reviews into:
- Positive
- Negative

### 3. Theme Extraction
Reviews were analyzed to identify key issues:
- Login Issues
- Performance Issues
- App Errors & Crashes
- OTP / Security Issues
- Transaction Issues
- User Satisfaction

### 4. Visualization
Matplotlib was used to generate:
- Sentiment distribution
- Rating distribution
- Bank-wise sentiment comparison
- Theme frequency analysis

---

## 📊 Key Findings

### 🔴 Main Issues
- App crashes and errors are the most frequent technical problem
- Transaction failures significantly impact user trust
- Performance issues (slow loading) affect usability

### 🟢 Strengths
- Many users report positive experience with usability
- General satisfaction remains high despite technical issues

---

## 🏦 Bank-Specific Insights

### CBE
- Strong usage but transaction reliability issues

### BOA
- Performance and stability concerns

### Dashen
- App crashes and UX inconsistency

---

## 💡 Recommendations

- Improve app stability and crash handling
- Optimize transaction processing speed
- Strengthen OTP and authentication systems
- Enhance backend infrastructure for scalability

---

## 📉 Limitations
- Sentiment bias toward negative experiences
- Short and unclear reviews affect NLP accuracy
- Limited metadata (no user demographics)

---

## 🚀 Conclusion
Mobile banking in Ethiopia is growing rapidly, but technical reliability remains a major challenge. Improving app performance and transaction stability will significantly enhance customer satisfaction and retention.

---

## 🛠️ Tools Used
- Python
- Pandas
- Scikit-learn
- Hugging Face Transformers
- Matplotlib
- Google Play Scraper
