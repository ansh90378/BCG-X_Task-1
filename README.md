# 📊 AI-Powered Financial Chatbot (GFC Project)
## 📌 Project Overview

This project consists of two major components:

Financial Data Analysis based on SEC 10-K filings

## Rule-Based Financial Chatbot Prototype

The objective is to transform structured financial data into interactive insights that support financial decision-making.

The analysis focuses on three publicly listed companies:

- Microsoft
- Tesla
- Apple

Financial data was manually extracted from SEC EDGAR 10-K filings and analyzed using Python.

## 🧾 Task 1: Financial Data Analysis
### 🔍 Data Source

Data was manually extracted from:

```
Fiscal years analyzed: 2023–2025 -> Item 8 – Consolidated Financial Statements -> SEC EDGAR database -> Form 10-K filings
```

### 📊 Financial Metrics Evaluated

The following key financial metrics were calculated:

- Revenue Growth (%)

- Net Income Growth (%)

- Profit Margin (%)

Debt Ratio

- Operating Cash Flow to Revenue (%)

- Equity Growth (%)

### 🧠 Key Insights
=> Microsoft

- Strong and consistent revenue growth

- Highest profit margins among peers

- Improving financial stability

- Superior cash conversion efficiency

=> Tesla

- Slowing revenue growth

- Significant margin compression

- Moderate leverage

- Lower cash efficiency compared to peers

=> Apple

- Stable revenue base

- Strong profitability

- Higher leverage structure

- Strong operating cash flow

### 📈 Tools Used

```
Python
Pandas
Scikit-learn (for scoring model)
Jupyter Notebook
```

## 🤖 Task 2: Rule-Based Financial Chatbot Prototype
### 🎯 Objective

Develop a simplified AI chatbot prototype capable of:

- Responding to predefined financial queries

- Fetching financial metrics dynamically

- Interpreting trends and financial stability

- Providing user-friendly explanations

### 🏗 Chatbot Design Principles

The chatbot was developed using:

Rule-based logic (if-else structure)

Structured financial data integration

Basic state management

Error handling for unsupported queries

#### 💬 Supported Queries

The chatbot can answer:

Q. What is the total revenue of a company?

Q. How has net income changed over the last year?

Q. Which company has the highest profit margin?

Q. Which company is financially most stable?

Q. Which company generates the strongest cash flow?

### 🧠 How It Works

- Loads structured CSV financial dataset

- Identifies user intent through keyword matching

- Retrieves relevant financial metrics

- Generates contextual financial insights

- Handles unrecognized queries gracefully

### ⚠ Limitations

- Supports predefined queries only

- No advanced NLP processing

- No machine learning adaptation

- Uses static financial dataset (not real-time)

### 📁 Project Structure

```
financial-chatbot-gfc/
│
├── EDGAR_database_ANALYSIS.ipynb
├── Financial_AI_chatbot.ipynb
├── EDGAR_database.csv
└── README.md
```

### 🚀 Future Enhancements

Integrate Natural Language Processing (NLP)

Add Machine Learning-based response adaptation

Deploy as Streamlit web application

Connect to real-time financial APIs

Implement conversation memory and personalization

### 🏁 Conclusion

This project demonstrates how raw financial data from regulatory filings can be:

- Structured

- Analyzed

- Interpreted

- Transformed into interactive financial intelligence

It serves as a foundational prototype for building more advanced AI-driven financial advisory systems.
