# Global Military Expenditure Trends (2004–2024)

An interactive Power BI dashboard built using data from the Stockholm International Peace Research Institute (SIPRI) to analyze global military spending patterns, economic burden, and geopolitical shifts across countries, regions, and time.

---

## 📌 Project Objectives
- Analyze how military expenditure has changed globally from 2004 to 2024
- Compare major military powers (USA, China, Russia, India)
- Evaluate defense spending relative to GDP
- Highlight India’s strategic position in the global defense landscape

---

## 📊 Data Source
Data used in this project is taken from:
**SIPRI Military Expenditure Database**
- Military expenditure by country (constant USD)
- Military expenditure as a percentage of GDP

---

## 🛠 Tools & Technologies
- **Power BI Desktop**
- **Power Query** for data cleaning
- **DAX** for calculations and measures
- **SIPRI open datasets**

---

## 🔄 Data Processing
- Removed region and header rows
- Replaced missing values (`...`, `xxx`) with null
- Unpivoted year columns to normalize time-series structure
- Created dimension tables for Year and Country
- Built a star schema data model for accurate filtering and analysis

---

## 📈 Dashboard Pages

### 1. Home
- Navigation hub for all analysis pages

### 2. The Big 3
- Comparison of USA, China, and Russia
- Spending growth trends and dominance

### 3. Global Trends
- World map of military spending
- Top spending countries
- Global expenditure trends over time
- Regional and GDP-based analysis

### 4. India Focus
- India’s military spending growth
- India vs China & Pakistan
- Economic burden (% of GDP)
- Spending growth index (base year 2004)

---

## 📊 Key Metrics (DAX)
- Total Military Spending (USD)
- Average % of GDP
- India Spending Index (2004 = 100)
- Global share of spending
- Top spender identification

---

## 🎯 Key Insights
- Global military spending has steadily increased since 2004
- A small number of countries dominate total expenditure
- Economic burden varies significantly across regions
- India shows stable, long-term growth with controlled GDP burden

---

## 📎 Use Cases
- Defense and geopolitical analysis
- Policy research
- Data visualization portfolio
- Academic and industry presentations

---

## 👤 Author
Joel Chandy  
MSc Data Science  

---

## 📜 License
This project uses open SIPRI data and is intended for educational and analytical purposes.
