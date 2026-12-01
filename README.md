# PRDA-02: Customer Satisfaction (CSAT) Analytics

A two-page Power BI dashboard analysing 32,941 customer-support contacts from October 2020. It covers contact volume, CSAT scores, contact reasons, channels, states and response-time categories, and it documents what the data can and cannot show.

Built as the Power BI capstone of the DataMites Certified Data Analyst (CDA) programme.

## Dashboard preview

### Page 1: Executive overview

![Executive overview](Screenshots/CSAT_Executive_Overview.png)

### Page 2: CSAT analysis

![CSAT analysis](Screenshots/CSAT_Analysis.png)

## Key findings

| Metric | Value |
|---|---:|
| Total contacts | 32,941 |
| Records with CSAT = 0 | 20,670 (62.7%) |
| Average CSAT, all records | 2.07 |
| Average CSAT, non-zero scores | 5.55 |
| Non-zero score rate | 37.3% |
| Scores of 7 or higher (% of all records) | 12.9% |
| Average contact duration | 25.0 minutes |
| Share labelled Within SLA | 62.6% |
| Billing Question share of contacts | 71.2% |

## Business insights

1. **Zero scores:** 62.7% of records have a CSAT score of zero. The meaning of zero is not documented or verified.
2. **Contact reasons:** Billing Question accounts for about 71.2% of all contacts.
3. **Response time:** Average non-zero CSAT is 5.62 (Above SLA), 5.56 (Below SLA) and 5.53 (Within SLA). The differences are small.
4. **Daily volume:** about 1,045 to 1,170 contacts per day across October 2020.
5. **Contact duration:** about 25 minutes on average, with no linear relationship to CSAT (correlation about -0.01).

The full written insights are in [insights/insights.pdf](insights/insights.pdf).

## Dashboard pages

- **Executive overview:** KPI cards, daily contact trend, channel mix, contact reasons, state distribution, CSAT by response time and CSAT score distribution.
- **CSAT analysis:** average CSAT by contact reason, channel and state, contact volume by response time, a channel slicer, key insights and data notes.

## Dataset

The original dataset has 32,941 customer-support records covering October 2020, with 13 fields on customer interactions, satisfaction scores, contact reasons, channels, response times, contact duration and call centre. The raw data is not included in this public repository to protect customer privacy.

## Methodology and definitions

- **Average CSAT (non-zero):** average of `csat_score` where the score is greater than zero.
- **Non-zero score rate:** records with a non-zero score divided by all records. This is not a confirmed survey response rate.
- **Scores of 7 or higher:** records with a score of 7 or more divided by all records.
- **Within SLA share:** records labelled Within SLA divided by all records. Source labels are kept as supplied.
- **State comparisons:** CSAT comparisons exclude states with fewer than 100 contacts. The overall state contact chart includes all states.
- **Daily trend:** 31 October has only one record and is excluded from the trend.

## Limitations

- The meaning of a zero CSAT score is not documented or verified.
- Exact SLA thresholds and category definitions were not provided.
- State-level CSAT averages use non-zero scores, so the scored samples are smaller than the contact counts.
- Differences in average CSAT across categories are small.
- Findings are descriptive and do not establish causation.
- The dataset covers October 2020 only.

## Repository structure

```text
PRDA-02-CSAT-Analytics/
├── README.md
├── insights/
│   └── insights.pdf
├── Powerbi/
│   └── PRDA-02_CSAT_Dashboard.pbix
├── Presentation/
│   └── PRDA-02_CSAT_Capstone_Presentation.pptx
└── Screenshots/
    ├── CSAT_Analysis.png
    └── CSAT_Executive_Overview.png
```

## How to open the dashboard

1. Download `Powerbi/PRDA-02_CSAT_Dashboard.pbix` and open it in Power BI Desktop.
2. The raw data is not included. To refresh, provide an authorised, anonymised copy of the dataset.
3. Update the source path in Home, Transform data, Data source settings.

## Skills demonstrated

- SQL: data extraction and export
- Power BI: dashboard development and visualisation
- DAX: measures and KPI calculations
- Data validation and interpretation
- Dashboard design
- Business insights and presentation

**Project:** PRDA-02 CSAT Analytics | **Category:** Data Analytics | **Course:** Certified Data Analyst (CDA), DataMites
