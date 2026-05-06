# 📊 Customer Churn Analysis

This project focuses on analyzing customer data to identify the main drivers of churn and propose data-driven strategies to reduce customer cancellations.

---

## 🚀 Objective

The goal of this project is to:

- Identify key factors that lead customers to cancel their service
- Understand behavioral patterns associated with churn
- Propose actionable strategies to improve customer retention

---

## 🧠 Business Context

A company with over 800,000 customers noticed a high churn rate across its user base.

This project analyzes customer data to answer:

- What causes customers to cancel?
- Which behaviors indicate high churn risk?
- How can the company reduce cancellations?

---

## ⚙️ Technologies Used

- Python
- Pandas
- Plotly

---

## 📂 Dataset

- Source: CSV file
- Data includes:
  - Contract type
  - Call center interactions
  - Payment delays
  - Cancellation status

---

## 🔍 Analysis Process

### 1. Data Cleaning
- Handling missing values
- Adjusting data types
- Filtering inconsistent data

### 2. Exploratory Data Analysis (EDA)
- Churn distribution analysis
- Behavioral pattern identification
- Feature-based comparisons

### 3. Data Filtering Simulation
- Simulated business rules to reduce churn
- Measured impact of interventions

---

## 📊 Visual Analysis

### 📌 Churn by Contract Type
![Churn by Contract](./assets/graphic-1.png)

---

### 📌 Churn vs Call Center Interactions
![Call Center Analysis](./assets/graphic-2.png)

---

### 📌 Churn vs Payment Delay
![Payment Delay Analysis](./assets/graphic-3.png)

---

## 💡 Key Insights

- Customers with **monthly contracts** have a significantly higher churn rate  
- Customers who contact the call center **more than 4 times always cancel**  
- Customers with **payment delays greater than 20 days always cancel**  

---

## 🚨 Proposed Actions

Based on the analysis, the following strategies were defined:

- Offer incentives for **annual and quarterly contracts**
- Create a **priority support team** for customers with 3+ call center interactions
- Trigger alerts when:
  - Customer has **15+ days of payment delay**
  - Customer contacts support multiple times

---

## 📈 Impact Simulation

After applying the proposed filters:

- Excluded high-risk scenarios:
  - Monthly contracts
  - Call center interactions > 4
  - Payment delay > 20 days

### ✅ Result:

- Churn reduced from **57% → 18%**

This demonstrates the potential impact of proactive interventions.

---

## 🧪 Code Example (Filtering Strategy)

```python
# Filtering high-risk scenarios

# Remove monthly contracts
table = table[table["duracao_contrato"] != "Monthly"]

# Limit call center interactions
table = table[table["ligacoes_callcenter"] <= 4]

# Limit payment delay
table = table[table["dias_atraso"] <= 20]