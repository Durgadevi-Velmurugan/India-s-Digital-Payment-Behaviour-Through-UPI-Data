# India's Digital Payment Behaviour Through UPI Data

## Project Overview
This project analyses NPCI payment data to understand how India pays digitally through UPI. It has two parts:
- A Python notebook for data cleaning and exploratory data analysis (EDA)
- A 4-page Power BI dashboard for the final insights

## Objectives
- Find which UPI apps lead the market
- Compare person-to-person (P2P) and person-to-merchant (P2M) payments
- Identify the top states and districts by UPI usage
- Compare the reliability of banks and products (UPI, AePS, NFS)

## Dataset
- **Source:** NPCI, via India Data Portal (IDP)
- **Period:** 2020 to September 2026 (some tables go back further)
- **Size:** 9 tables, about 120K records

| Table | What it shows |
|---|---|
| Bankwise BDTD | Approval, business decline, and technical decline by bank |
| Bankwise Chargeback | Disputes raised against each bank |
| Bankwise Downtime | Incidents and downtime hours by bank |
| Crossproduct Headline | Monthly volume and value for UPI, IMPS, and NETC |
| UPI Appwise Transaction | Volume and value by UPI app |
| UPI P2P vs P2M | Person-to-person vs merchant payments |
| UPI Merchant Segment | Payments by broad merchant type |
| UPI State and District | Usage by state and district |
| UPI Merchant Category | Spending by merchant category |

## Tools Used
- Python: Pandas, NumPy, Matplotlib, Seaborn
- Google Colab
- Power BI: data modelling, DAX measures, interactive dashboard

## Data Cleaning (Python)
- Handled missing values (filled counts with 0, labelled totals, dropped empty rows)
- Checked and removed duplicates
- Renamed columns and dropped unneeded ones
- Fixed data types (dates, downtime hours from HH:MM to numbers)
- Fixed impossible values (percentages above 100, negative counts)
- Applied a log transformation to skewed volume and value columns
- Created new fields: year, month, quarter, P2M share %, average ticket size

## Dashboard Pages (Power BI)
1. **UPI Overview:** total volume, value, P2M share, average ticket size, growth trends
2. **Apps and Market Share:** top apps by volume and value
3. **States and Districts:** top states and districts, state share of value
4. **Bank Reliability:** approval rate, declines, chargebacks, downtime

The dashboard uses slicers, drill-down, and page navigation.

## Key Insights
- UPI volume has grown every year since 2020.
- P2M payments have been larger than P2P payments since 2023.
- PhonePe and Google Pay handle most of the volume.
- Maharashtra leads in UPI usage, followed by Karnataka and Uttar Pradesh.
- UPI is the most reliable product, and AePS has the lowest approval rate.
- A large share of volume is not assigned to any state ("Unclassified").

## Recommendations
- Banks should reduce technical declines, especially for AePS and NFS.
- Merchants should accept UPI, because merchant payments are the fastest-growing segment.
- Smaller apps need offers and partnerships to compete with the two leaders.
- States with low usage can be targeted with awareness and merchant onboarding.




## Author
**Durgadevi Velmurugan**
GitHub: [Durgadevi-Velmurugan](https://github.com/Durgadevi-Velmurugan)
