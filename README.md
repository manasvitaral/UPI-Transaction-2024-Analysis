# UPI Transactions Analysis -- 2024 \| Power BI Dashboard

### **UPI Transaction Analysis \| Power BI Data Analytics Project**

------------------------------------------------------------------------

# 📝 Short Description

This project analyses 250,000 UPI transaction records from 2024 to
understand how transactions are performed across merchant categories,
transaction types, customer age groups, banks, and Indian states. The
dashboard turns transaction-level data into visual insights that can
help identify performance patterns, areas requiring investigation, and
potential business opportunities.

------------------------------------------------------------------------

# 🎯 Project Purpose

The goal of this dashboard is to provide a consolidated view of UPI
transaction performance in 2024 and answer business questions such as:

-   How many transactions were performed, and what was their total
    value?
-   Which transaction types and merchant categories contribute most to
    transaction activity and value?
-   How do transaction patterns differ across age groups, days, and
    hours?
-   How does transaction performance vary across sender and receiver
    banks?
-   Which states contribute the most transaction volume and value?
-   What patterns appear in failed and fraud-flagged transactions?
-   What areas should management investigate or prioritise?

------------------------------------------------------------------------

# 🛠 Tech Stack

The dashboard was built using the following technologies:

-   **Microsoft Power BI Desktop** -- Dashboard development and data
    visualisation
-   **Power Query** -- Data preparation and transformation
-   **DAX (Data Analysis Expressions)** -- Calculated columns, measures,
    and KPIs
-   **CSV** -- Source dataset format

------------------------------------------------------------------------

# 📂 Data Source

**Source:** Kaggle

-   **Dataset:** [UPI Transactions 2024 Dataset --
    Kaggle](https://www.kaggle.com/datasets/skullagos5246/upi-transactions-2024-dataset)
-   **File used:** `upi_transactions_2024.csv`
-   **Records:** 250,000 transactions
-   **Fields:** 17 columns
-   **Period:** 2024

The dataset contains transaction-level information, including:

  -----------------------------------------------------------------------
  Category                            Fields
  ----------------------------------- -----------------------------------
  Transaction details                 Transaction ID, timestamp,
                                      transaction type, amount (INR),
                                      transaction status

  Merchant information                Merchant category

  Customer demographics               Sender age group, receiver age
                                      group

  Banking and geography               Sender state, sender bank, receiver
                                      bank

  Payment technology                  Device type, network type

  Fraud and time attributes           Fraud flag, hour of day, day of
                                      week, weekend indicator
  -----------------------------------------------------------------------

**Data note:** The Kaggle dataset is described as synthetic/simulated
UPI transaction data. It is suitable for practising data analysis and
dashboard development, but it should not be treated as actual customer
transaction records or official NPCI statistics. Fraud flags represent
records marked by the dataset; they should not automatically be
interpreted as independently confirmed fraud cases.

------------------------------------------------------------------------

# ⭐ Dashboard Features & Highlights

## 📌 Business Problem

Digital payment platforms need to understand transaction activity,
monitor payment reliability, recognise customer and merchant patterns,
and identify transactions that may require fraud investigation.

## 🎯 Goal of the Dashboard

The goal of this dashboard is to provide a consolidated view of UPI
transaction performance in 2024 and answer business questions such as:

-   How many transactions were performed, and what was their total
    value?
-   Which transaction types and merchant categories contribute most to
    transaction activity and value?
-   How do transaction patterns differ across age groups, days, and
    hours?
-   How does transaction performance vary across sender and receiver
    banks?
-   Which states contribute the most transaction volume and value?
-   What patterns appear in failed and fraud-flagged transactions?
-   What areas should management investigate or prioritise?

------------------------------------------------------------------------

# 📊 Dashboard Walkthrough

## 1️⃣ Executive Overview

This page provides a high-level summary of overall UPI activity.

### KPIs and Visuals

-   Total transactions
-   Total transaction value
-   Average transaction amount
-   Success rate
-   Failure rate
-   Monthly transaction trends
-   Transaction status distribution

## 2️⃣ Transaction Types & Merchant Analysis

This page analyses transaction activity across transaction types and
merchant categories.

### Visuals

-   Transaction volume by transaction type
-   Transaction value and volume by merchant category
-   Average transaction amount comparisons
-   Merchant-category failure-rate analysis

## 3️⃣ Customer Behavior

This page explores transaction patterns across customer age groups,
days, and hours.

### Visuals

-   Transaction activity by sender age group
-   Weekday versus weekend activity
-   Hourly transaction patterns
-   Average transaction amount by age group
-   Day-of-week and device-related comparisons

## 4️⃣ Bank Performance

This page compares transaction performance across sender and receiver
banks.

### Visuals

-   Sender-bank and receiver-bank transaction volumes
-   Bank-wise transaction values
-   Sender-side and receiver-side failure-rate comparisons
-   Average transaction amount by sender bank

## 5️⃣ Geographical Analysis

This page explores UPI transaction patterns across Indian states.

### Visuals

-   State-wise transaction volume map
-   Transaction value and average transaction amount by state
-   State-wise failure rates and failed transaction counts
-   Success and failure distribution across states

## 6️⃣ Fraud Detection

This page analyses fraud-flagged transactions and identifies patterns
that may require further investigation.

### Visuals

-   Fraud-flagged transaction count and rate
-   Average transaction amount: flagged versus non-flagged
-   Fraud-flag rates by merchant category
-   Flagged transaction counts by transaction type, sender age group,
    hour, and sender bank
-   Transaction status distribution among fraud-flagged records

## 7️⃣ Business Insights & Recommendations

The final page summarizes the major findings and potential business
actions.

### Key Sections

-   Three major findings from the analysis
-   Biggest identified operational concern
-   Management investigation priorities
-   Customer segments to focus on
-   Recommendations for improving transaction success and monitoring
    fraud risks
-   Potential merchant, customer-engagement, and payment-reliability
    opportunities

------------------------------------------------------------------------

# 💡 Business Impact & Insights

This dashboard provides valuable insights for business leaders and
decision-makers by:

-   Identifying differences in transaction activity and value across
    merchant categories.
-   Highlighting bank-wise and state-wise transaction failure patterns
    that may require investigation.
-   Revealing customer transaction patterns across age groups, days, and
    hours.
-   Identifying transaction types and merchant categories with more
    fraud-flagged records.
-   Supporting operational improvements using data-driven
    recommendations.
-   Helping businesses prioritise payment reliability, fraud monitoring,
    and customer engagement initiatives.

------------------------------------------------------------------------

# 📈 Key Findings

-   **Merchant activity:** Shopping recorded the highest transaction
    value, while Grocery recorded the highest transaction count. This
    suggests different opportunities across higher-value purchases and
    frequent everyday payments.
-   **Bank performance:** Transaction volume and value leaders were not
    necessarily the banks with the lowest failure rates. Sender-side and
    receiver-side performance should therefore be monitored separately.
-   **Customer behaviour:** The 26--35 age group recorded the highest
    transaction volume, while the 36--45 age group recorded the highest
    average transaction amount.
-   **Payment reliability:** The overall transaction failure rate was
    approximately 4.95%. Bank-wise, merchant-category, and state-wise
    differences provide areas for further investigation.
-   **Fraud monitoring:** Approximately 0.19% of transactions were
    marked as fraud-flagged in the dataset. Flagged records showed a
    higher average transaction amount than non-flagged records.

These are descriptive findings from the dataset, not proof of the causes
of payment failures or fraudulent activity. For example, a higher number
of flagged transactions does not necessarily mean a group has a higher
fraud risk; comparisons of rates and transaction volumes are also
important.

------------------------------------------------------------------------

# 🎯 Business Recommendations

Based on the observed patterns, the dashboard suggests that a business
could:

1.  Investigate bank-wise and state-wise failure-rate differences to
    understand recurring payment issues.
2.  Monitor merchant categories with relatively higher failure rates.
3.  Track failure reasons and error codes in a production environment to
    identify root causes.
4.  Use transaction patterns to improve customer engagement across
    important customer segments.
5.  Review fraud alerts using risk-based investigation rather than
    treating every flagged record as confirmed fraud.
6.  Strengthen merchant relationships in categories with strong
    transaction value or frequent transaction activity.

These recommendations are intended as investigation priorities and
potential actions. The dataset does not contain failure reasons,
confirmed fraud outcomes, or customer identifiers, so it cannot
establish root causes or individual customer behaviour.

------------------------------------------------------------------------

# 🚀 Future Improvements

-   Integrate live transaction data where an authorised data source is
    available.
-   Add transaction failure reasons and error codes to investigate the
    root causes of failed payments.
-   Include confirmed fraud outcomes to evaluate fraud-detection
    performance.
-   Add customer segmentation when suitable customer-level data is
    available.
-   Extend the analysis with additional time-period comparisons.

------------------------------------------------------------------------

# 📷 Dashboard Preview

Add your exported dashboard screenshots to a folder named `screenshots/`
in the repository, then update the filenames below if needed.

-   Executive Overview

![Executive Overview](screenshots/01-executive-overview.png)

-   Transaction Types & Merchant Analysis

![Transaction Types & Merchant
Analysis](screenshots/02-transaction-merchant-analysis.png)

-   Customer Behavior

![Customer Behavior](screenshots/03-customer-behavior.png)

-   Bank Performance

![Bank Performance](screenshots/04-bank-performance.png)

-   Geographical Analysis

![Geographical Analysis](screenshots/05-geographical-analysis.png)

-   Fraud Detection

![Fraud Detection](screenshots/06-fraud-detection.png)

-   Business Insights & Recommendations

![Business Insights & Recommendations](screenshots/07-conclusion.png)

**Demo:** Add a link to a dashboard walkthrough video or GIF here if
available.

------------------------------------------------------------------------

# 📂 Project Files

``` text
UPI-Transactions-Analysis-2024/
│
├── UPI Analysis.pbit
├── README.md
└── screenshots/
    ├── 01-executive-overview.png
    ├── 02-transaction-merchant-analysis.png
    ├── 03-customer-behavior.png
    ├── 04-bank-performance.png
    ├── 05-geographical-analysis.png
    ├── 06-fraud-detection.png
    └── 07-conclusion.png
```

## How to Open the Project

1.  Download or clone this repository.
2.  Open the `.pbit` Power BI template using **Microsoft Power BI
    Desktop**.
3.  When prompted, provide the path to the `upi_transactions_2024.csv`
    dataset or configure the data source used by the template.
4.  Apply the required data-source settings and refresh the report.
5.  Explore the report pages and interact with the available visuals and
    filters.

> The `.pbit` file is a Power BI template. It may prompt you to
> configure the data source when opened. Include the source CSV in your
> repository only if you have permission to redistribute it; otherwise,
> provide the Kaggle dataset link above.

------------------------------------------------------------------------

# ⚠️ Limitations

-   The source is a synthetic/simulated dataset, not a live UPI
    transaction feed or official NPCI dataset.
-   The dataset does not include customer IDs, so individual customer
    journeys cannot be tracked.
-   Failure reasons and processing durations are not available, so the
    root causes of failed transactions cannot be determined.
-   Fraud-flagged records are not necessarily confirmed fraud cases.
-   The dataset contains sender-state information; it does not support
    receiver-state or inter-state transaction-flow analysis.

------------------------------------------------------------------------

# 👤 Author

**\[Manasvi Taral\]**\
Data Analytics \| Power BI \| Data Visualisation

------------------------------------------------------------------------

*This project was created for learning and portfolio purposes to
demonstrate data analysis, DAX, Power Query, dashboard design, and
business storytelling using Power BI.*
