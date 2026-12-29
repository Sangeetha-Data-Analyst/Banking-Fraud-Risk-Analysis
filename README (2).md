# Banking Fraud Risk Analysis

An Excel-based exploratory and analytical project examining 10,000
banking transactions to identify fraud patterns, compare legitimate and
fraudulent activity, and translate the findings into practical
risk-monitoring recommendations.

## Project Overview

This project analyses transaction-level banking data using Microsoft
Excel. It combines data-quality checks, exploratory data analysis (EDA),
PivotTable analysis, an interactive dashboard, and a business-insights
summary.

The objective is to understand the overall fraud rate, explore how fraud
varies across transaction and customer-risk indicators, and identify
patterns that could help a bank prioritise further investigation.

## Business Problem

Banks process large volumes of transactions, making it important to
identify patterns associated with potentially fraudulent activity. This
project explores questions such as:

-   What proportion of transactions are flagged as fraudulent?
-   How does fraud vary by payment channel and authentication method?
-   Do higher anomaly scores correspond to higher fraud rates?
-   Do device-risk scores or repeated login attempts show a clear
    relationship with fraud?
-   What practical monitoring actions can be recommended from the
    analysis?

## Dataset

-   **Source file:** `banking_transactions.csv`
-   **Records:** 10,000 transactions
-   **Columns:** 20
-   **Target field:** `fraud_flag`
-   **Data-quality checks:** 0 missing values and 0 duplicate records
    were identified.

The dataset includes transaction, channel, authentication, account,
device-risk and behavioural information. Fields used in the analysis
include `transaction_id`, `transaction_amount`, `login_attempts`,
`device_risk_score`, `transfer_frequency`, `anomaly_score`,
`account_age_days`, `transaction_time_hour`,
`failed_transactions_last_30d`, `avg_monthly_balance`,
`daily_transaction_count`, `geo_distance_km`,
`session_duration_minutes`, `transaction_velocity_score`,
`payment_channel`, `authentication_type`, `card_present_flag` and
`fraud_flag`.

## Tools and Techniques

-   **Microsoft Excel**
-   Data-quality checks and structured data tables
-   Exploratory data analysis
-   PivotTables and PivotCharts
-   Calculated percentages and summary metrics
-   Interactive Excel slicers
-   Dashboard design and business interpretation

## Analysis Workflow

1.  **Data preparation** -- reviewed the source data, checked for
    missing values and duplicates, and organised the dataset for
    analysis.
2.  **Exploratory data analysis** -- examined transaction
    characteristics and compared fraudulent with legitimate
    transactions.
3.  **PivotTable analysis** -- calculated transaction counts and
    fraud/legitimate percentages across payment channel, authentication
    type, anomaly-score bands, device-risk bands and login-attempt
    groups. Additional comparisons included transaction amounts and
    other behavioural indicators.
4.  **Dashboard development** -- created KPI summaries and charts to
    communicate the results. Slicers allow the dashboard to be explored
    interactively.
5.  **Insights and recommendations** -- summarised the strongest
    observed patterns and translated them into business-focused
    recommendations.

## Key Findings

### Overall transaction profile

  Metric                          Result
  ----------------------------- --------
  Total transactions              10,000
  Legitimate transactions          8,749
  Fraudulent transactions          1,251
  Legitimate transaction rate     87.49%
  Fraud transaction rate          12.51%

### Fraud by payment channel

  Payment channel     Fraud rate
  ----------------- ------------
  ATM                     13.00%
  Mobile App              12.82%
  Web Banking             12.32%
  POS Terminal            11.43%

Mobile App recorded the highest transaction volume, with 4,804
transactions. ATM had the highest fraud rate among the four payment
channels in this dataset.

### Fraud by authentication type

  Authentication type           Fraud rate
  --------------------------- ------------
  OTP                               13.08%
  Password Only                     12.76%
  Biometric                         12.05%
  Two-Factor Authentication         11.62%

OTP had the highest observed fraud rate among the authentication
categories. These results are descriptive and do not, on their own,
establish that an authentication method causes or prevents fraud.

### Anomaly score

Fraud rates increased sharply across the higher anomaly-score bands.

  Anomaly-score band     Fraud rate
  -------------------- ------------
  0.00--0.19                  0.00%
  0.20--0.39                  0.17%
  0.40--0.59                  6.39%
  0.60--0.79                 58.15%
  0.80--0.99                 91.31%

The 0.80--0.99 band showed the strongest association with fraud in the
analysis, making anomaly score a particularly useful indicator for
prioritising transactions for review.

### Other indicators

-   **Device-risk score:** Fraud rates remained comparatively stable
    across the analysed score bands, at approximately 11.09%--12.99%.
    Device-risk score had limited standalone discriminatory value in
    this dataset.
-   **Login attempts:** Fraud rates were relatively consistent across
    the login-attempt groups, ranging from approximately 12.22% to
    12.68%. No clear increasing trend was observed.
-   **Transaction amount:** Average and median transaction amounts were
    compared between fraudulent and legitimate transactions. The
    difference in these summary measures was not large enough to treat
    transaction amount alone as a decisive fraud indicator.

## Dashboard

The Excel dashboard contains four headline KPIs:

-   Total Transactions
-   Fraudulent Transactions
-   Fraud Rate
-   Legitimate Rate

It also includes visual comparisons of fraud and legitimate
transactions, fraud rates by payment channel, authentication type,
anomaly score, device-risk score and login-attempt group, plus a
transaction-amount comparison.

Three slicers provide interactive filtering:

-   `payment_channel`
-   `authentication_type`
-   `fraud_flag`

The slicers are connected to the relevant PivotTables and PivotCharts so
users can explore the dashboard using the available categories.

## Business Recommendations

1.  **Prioritise high anomaly scores** -- route transactions in higher
    anomaly-score bands for enhanced review, with particular attention
    to the 0.80--0.99 band.
2.  **Use multiple risk signals** -- combine anomaly scores with
    transaction, device, account and behavioural indicators rather than
    relying on a single field.
3.  **Review authentication patterns** -- investigate suspicious
    authentication activity and assess it alongside other
    transaction-risk signals.
4.  **Monitor channel-level performance** -- continue tracking fraud
    rates across ATM, mobile app, POS terminal and web banking channels.
5.  **Use risk-based alerts** -- consider alerts and investigation
    thresholds informed by validated risk patterns, and regularly review
    their effectiveness.

## Project Structure

``` text
Banking-Fraud-Risk-Analysis/
│
├── banking_transactions.csv
├── Banking_Fraud_Risk_Analysis.xlsx
└── README.md
```

The filenames above are suggested repository names; adjust them to match
the files you upload.

## How to Use

1.  Download or clone this repository.
2.  Open `Banking_Fraud_Risk_Analysis.xlsx` in Microsoft Excel.
3.  Review the `Raw_Data` and `EDA` worksheets for the source data and
    exploratory analysis.
4.  Open `Pivot_Analysis` to inspect the supporting PivotTables.
5.  Open `Dashboard` and use the slicers to explore the transaction
    patterns.
6.  Review `Insights` for the executive summary, key findings and
    business recommendations.

## Limitations

-   The findings describe patterns in this dataset and should not be
    interpreted as proof of causation.
-   Fraud rates for individual categories may be influenced by the
    number and mix of transactions in each category.
-   The analysis is an exploratory Excel project, not a production
    fraud-detection system or a validated predictive model.
-   Operational decisions should be supported by further validation,
    monitoring and investigation.

## Conclusion

The analysis of 10,000 banking transactions found that 12.51% were
flagged as fraudulent. The clearest pattern was the sharp increase in
fraud rates across higher anomaly-score bands, while device-risk scores
and login-attempt groups showed comparatively stable rates.

The project demonstrates how Excel can be used to prepare and explore
transaction data, analyse fraud patterns, build an interactive
dashboard, and communicate findings through practical business
recommendations.

------------------------------------------------------------------------

**Project focus:** Data Analysis \| Banking \| Fraud Risk \| Microsoft
Excel
