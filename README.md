# 📊 Telco Customer Churn Dashboard – Churn Analytics & Insights

[![Power BI](https://img.shields.io/badge/Power_BI-Desktop-blue?logo=powerbi)](https://powerbi.microsoft.com/) 
[![DAX](https://img.shields.io/badge/Language-DAX-purple)](https://learn.microsoft.com/en-us/dax/)
[![Analytics](https://img.shields.io/badge/Type-Churn_Analytics-green)](https://github.com)

A comprehensive Power BI solution built to analyze telecom customer churn patterns and identify key factors influencing customer retention. It transforms raw customer data into actionable insights — empowering management to identify churn-prone segments, design retention strategies, and improve business decisions through data-driven analytics.

---

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Project Objective](#project-objective)
- [Dataset Description](#dataset-description)
- [Data Model Architecture](#data-model-architecture)
- [DAX Measures](#dax-measures)
- [Dashboard Features](#dashboard-features)
- [Installation & Prerequisites](#installation--prerequisites)
- [How to Use](#how-to-use)
- [Key Insights](#key-insights)
- [Tech Stack](#tech-stack)

---

## 📊 Project Overview

This Power BI project provides an **interactive view of telecom customer churn patterns and retention metrics** using customer demographics, contract types, services, and billing behavior. It enables monitoring of:

- 📈 **Churn patterns and rates** (overall and by segment)
- 👥 **Customer demographics** (gender, senior citizen status, partner, dependents)
- 📋 **Contract and service analysis** (contract types, internet service, add-on services)
- 💳 **Billing and payment behavior** (monthly charges, total charges, payment methods)
- 🔍 **Customer segmentation** (tenure ranges, service combinations)
- 📊 **Retention insights** (high-churn customer groups, retention drivers)

---

## 🎯 Project Objective

To analyze telecom customer churn patterns and identify key factors influencing customer retention:

✅ **Churn rate monitoring** across customer segments  
✅ **Customer segmentation** by contract type, payment method, and demographics  
✅ **Retention analysis** to identify churn-prone customer groups  
✅ **Service impact assessment** on customer retention  
✅ **Revenue impact** analysis from churned vs. retained customers  
✅ **Data-driven retention strategies** for improved customer satisfaction  

---

## 📋 Dataset Description

### Table Used

**`WA_Fn-UseC_-Telco-Customer-Churn`**

**Dataset Size:** ~7,000 rows, 21 columns  
**Source:** Kaggle (Telco Customer Churn Dataset)

### Key Columns

| Column | Data Type | Description |
|--------|-----------|-------------|
| **customerID** | Text | Unique identifier for each customer |
| **gender** | Text | Male / Female |
| **SeniorCitizen** | Text | Indicates if the customer is a senior citizen |
| **Partner** | Text | Whether the customer has a partner |
| **Dependents** | Text | Whether the customer has dependents |
| **tenure** | Whole Number | Number of months the customer has stayed |
| **PhoneService** | Text | Whether phone service is active |
| **MultipleLines** | Text | Whether multiple lines are active |
| **InternetService** | Text | DSL, Fiber optic, or None |
| **OnlineSecurity** | Text | Online security subscription |
| **OnlineBackup** | Text | Online backup subscription |
| **DeviceProtection** | Text | Device protection plan |
| **TechSupport** | Text | Tech support plan |
| **StreamingTV** | Text | Streaming TV service |
| **StreamingMovies** | Text | Streaming movie service |
| **Contract** | Text | Month-to-month, One year, or Two year |
| **PaperlessBilling** | Text | Indicates if billing is paperless |
| **PaymentMethod** | Text | Payment type used by customer |
| **MonthlyCharges** | Decimal | Amount billed per month |
| **TotalCharges** | Decimal | Total amount billed |
| **Churn** | Text | Indicates if the customer churned ("Yes" / "No") |

---

## 🏗️ Data Model Architecture

The dashboard uses a **single fact table** containing all customer and churn data:

```
WA_Fn-UseC_-Telco-Customer-Churn
├── Customer Demographics (customerID, gender, SeniorCitizen, Partner, Dependents)
├── Service Details (PhoneService, MultipleLines, InternetService, OnlineSecurity, OnlineBackup, DeviceProtection, TechSupport, StreamingTV, StreamingMovies)
├── Contract & Billing (Contract, PaperlessBilling, PaymentMethod)
├── Financial Metrics (MonthlyCharges, TotalCharges, tenure)
└── Churn Status (Churn)
```

---

## 🧮 DAX Measures

All measures are built using DAX calculations for real-time KPI computation.

### Customer Metrics

#### 1️⃣ Total Customers
```dax
Total Customers = COUNTROWS('WA_Fn-UseC_-Telco-Customer-Churn')
```
**Description:** Counts total customers  
**Use Case:** Customer base size, KPI card

### Churn Metrics

#### 2️⃣ Churned Customers
```dax
Churned Customers = CALCULATE(COUNTROWS('WA_Fn-UseC_-Telco-Customer-Churn'), 'WA_Fn-UseC_-Telco-Customer-Churn'[Churn] = "Yes")
```
**Description:** Counts customers who churned  
**Use Case:** Churn volume tracking, retention analysis

#### 3️⃣ Churn Rate (%)
```dax
Churn Rate (%) = DIVIDE([Churned Customers], [Total Customers], 0)
```
**Description:** Calculates churn rate percentage  
**Use Case:** Churn rate KPI, segment comparison

### Billing Metrics

#### 4️⃣ Avg Monthly Charges
```dax
Avg Monthly Charges = AVERAGE('WA_Fn-UseC_-Telco-Customer-Churn'[MonthlyCharges])
```
**Description:** Average monthly billing per customer  
**Use Case:** Revenue tracking, customer value assessment

---

## 📈 Dashboard Features

### 1️⃣ Churn Performance Metrics
- Total Customers KPI card
- Churned Customers KPI card
- Churn Rate (%) gauge/metric
- Avg Monthly Charges KPI card

### 2️⃣ Demographic Analysis
- Churn by gender
- Churn by senior citizen status
- Churn by partner status
- Churn by dependents status

### 3️⃣ Service & Contract Analysis
- Churn by contract type (Month-to-month, One year, Two year)
- Churn by internet service (DSL, Fiber optic, None)
- Churn by payment method
- Impact of add-on services (Online Security, Online Backup, Tech Support, Streaming services)

### 4️⃣ Retention Insights
- Churn distribution by tenure ranges
- Customer segmentation analysis
- Retention drivers visualization
- Service combination impact on churn

### 5️⃣ Interactive Filters & Slicers
- Filter by contract type
- Filter by internet service
- Filter by payment method
- Filter by demographics (gender, senior citizen, partner, dependents)
- Cross-filtering across all visuals

---

## ⚙️ Installation & Prerequisites

### System Requirements
- **Microsoft Power BI Desktop** (Latest version recommended)
- **Windows 10** or later
- **2GB RAM** minimum (4GB+ recommended)
- **1GB** free disk space

### Installation Steps

```
1. Download Power BI Desktop
   → https://powerbi.microsoft.com/downloads/

2. Download the Dashboard File
   → Telco_Customer_Churn.pbix

3. Open Power BI Desktop

4. File → Open → Select Telco_Customer_Churn.pbix

5. Wait for data model to load

6. Click "Refresh" to load latest data
```

---

## 📊 How to Use

### Viewing the Dashboard

**Step 1: Open the File**
```
Power BI Desktop → File → Open → Telco_Customer_Churn.pbix
```

**Step 2: Navigate Between Pages**
- Switch between different dashboard views using tabs
- Each tab shows different churn analysis perspectives

**Step 3: Use Interactive Elements**

| Feature | Action |
|---------|--------|
| **Slicers** | Click to filter by Contract Type, Internet Service, Payment Method, Demographics |
| **KPI Cards** | View summary metrics at a glance |
| **Charts & Graphs** | Hover to see tooltips with detailed values |
| **Cross-Filtering** | Click on chart elements to filter other visuals |

### Interpreting the Data

- **KPI Cards** → Quick summary of churn and customer metrics
- **Column Charts** → Churn comparison across categories (contract, service, payment)
- **Pie/Donut Charts** → Churn proportion breakdown (churned vs. retained)
- **Tables** → Detailed customer-level churn data
- **Bar Charts** → Demographic churn distribution

---

## 💡 Key Insights

### Churn Analysis
✅ Track **churn rate** from total vs. churned customers  
✅ Identify **churn-prone customer segments** by contract type  
✅ Analyze **tenure impact** on customer retention  
✅ Compare **churn across payment methods**  

### Customer Segmentation
✅ Monitor **churn by demographics** (gender, senior citizen, partner, dependents)  
✅ Identify **high-risk customer groups** for targeted retention  
✅ Track **customer lifetime value** through monthly and total charges  

### Service Impact
✅ Assess **service combinations** correlation with churn  
✅ Identify **add-on services** (Tech Support, Online Backup) impact on retention  
✅ Analyze **internet service type** influence on churn  

### Revenue & Retention
✅ **Revenue impact** analysis from churned vs. retained customers  
✅ **Average billing** trends by customer segment  
✅ **Retention opportunities** for high-value customers  

### Strategic Decision-Making
✅ **Identify early** churn-prone segments  
✅ **Design retention offers** for high-risk customers  
✅ **Improve customer satisfaction** through data-driven insights  
✅ **Enhance business decisions** with Power BI analytics  

---

## 🧰 Tech Stack

| Component | Technology |
|-----------|------------|
| **Platform** | Power BI Desktop |
| **Language** | DAX (Data Analysis Expressions) |
| **Data Model** | Fact Table (Tabular Model) |
| **Data Source** | WA_Fn-UseC_-Telco-Customer-Churn (Kaggle) |
| **Visualization** | Power BI native visuals |

---

## 📁 Project Files

**File:** `Telco_Customer_Churn.pbix`
- Power BI report file
- Contains all data model, measures, and visuals
- Ready for immediate use
- Scalable for production environments

---

## 🎓 Learning Outcomes

By working with this dashboard, you'll gain proficiency in:

✅ **Single fact table data modeling** in Power BI  
✅ **DAX formula creation** for churn metrics  
✅ **KPI development** for customer retention tracking  
✅ **Interactive dashboard design** with cross-filtering  
✅ **Customer churn analytics** principles and techniques  
✅ **Segmentation analysis** for targeted strategies  
✅ **Business intelligence** fundamentals  
✅ **Telecom industry analytics** best practices  

---

## 📝 Notes

- Dataset contains **~7,000 telecom customer records** with churn indicators
- All **DAX measures are production-ready** and optimized
- **Single fact table** structure enables efficient calculations
- **Multiple filter dimensions** allow flexible churn analysis
- Dashboard provides actionable insights for **customer retention strategies**
- **Kaggle dataset** source ensures data quality and relevance

---

*This Power BI Telco Customer Churn Dashboard project demonstrates practical business intelligence expertise in customer analytics, combining fact table data modeling with DAX calculations and interactive visualizations to enable data-driven decisions through comprehensive monitoring of churn patterns, customer segmentation, and retention opportunities across demographics, contract types, services, and billing behaviors.*
