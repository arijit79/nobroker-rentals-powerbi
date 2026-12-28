# NoBroker Rental Demand and Price Analysis

## Overview

This is a learning portfolio project by Arijit Majumder, MBA Data Analytics graduate and fresher Data Analyst.
Industry: Real estate. Primary tool: Power BI. Dashboard font: Palatino style book serif.

Business question: Which city and home size combinations convert enquiries before listings go stale?

## Data honesty note

The dataset is clearly labelled realistic synthetic data generated for learning.
It is not internal company data and it does not claim any real company performance.
Every insight below was computed from the included cleaned CSV with 3,840 records.

## Dashboard

![Dashboard](dashboard.png)

The dashboard uses a company inspired colour theme, KPI cards, a category bar chart,
a monthly trend, an outcome rate chart and a scatter view. It is not a plain white template.

## Key insights

| Metric | Value | Business meaning |
|---|---|---|
| Records analysed | 3,840 | Enough rows to compare categories and months with stable averages |
| Total monthly rent inr | 20.67 crore INR | Overall scale of the analysed activity |
| Average monthly rent inr | 53,833 INR | Typical value before skew is considered |
| Median monthly rent inr | 51,053 INR | Midpoint record, useful beside the mean |
| Average days listed | 45.3 | Operating level of the secondary driver |
| Enquiry Converted rate | 32.1% | Share of records reaching the tracked outcome |
| Top category | Studio | Largest contributor at 23.8% of total value |
| Top segment | Gurugram | Largest segment at 17.2% of total value |
| Peak month | July 2025 | Highest monthly total at 1.85 crore INR |
| Correlation, value with secondary metric | 0.37 | Direction and strength of association, not causation |
| Average rating | 3.95 out of 5 | Experience quality signal in the synthetic records |

## Category summary

| Bhk Type | Records | Total value | Outcome rate |
|---|---|---|---|
| Studio | 691 | 4.92 crore INR | 39.1% |
| 4 BHK | 716 | 4.62 crore INR | 32.4% |
| 1 BHK | 1,034 | 3.99 crore INR | 31.1% |
| 3 BHK | 701 | 3.85 crore INR | 29.7% |
| 2 BHK | 698 | 3.30 crore INR | 28.5% |

## Segment summary

| City | Records | Total value | Outcome rate |
|---|---|---|---|
| Gurugram | 647 | 3.55 crore INR | 31.8% |
| Hyderabad | 666 | 3.53 crore INR | 34.1% |
| Bengaluru | 666 | 3.50 crore INR | 31.5% |
| Mumbai | 625 | 3.40 crore INR | 29.9% |
| Chennai | 628 | 3.39 crore INR | 34.1% |
| Pune | 608 | 3.31 crore INR | 30.8% |

## Process, step by step

1. Framed the business question before touching the data, so every chart answers a decision.
2. Generated clearly labelled synthetic records with a fixed random seed for reproducibility.
3. Checked missing values, duplicates, date range and numeric ranges after generation.
4. Standardised category and segment labels so grouping does not split the same label twice.
5. Created the cleaned CSV with one row per record and typed columns for monthly_rent_inr, days_listed and enquiry_converted.
6. Aggregated by bhk_type to compare volume, total value, average value and outcome rate together.
7. Aggregated by city to see whether segment mix explains category differences.
8. Built a monthly trend to separate steady movement from one month spikes.
9. Compared mean with median to spot skew from large records.
10. Measured correlation between monthly_rent_inr and days_listed and treated it as association, not proof of cause.
11. Ranked categories and segments so recommendations start where impact is largest.
12. Designed the dashboard with KPI cards first, then category, trend, outcome and scatter views.
13. Used Palatino style book serif on the dashboard so this project has its own visual identity.
14. Wrote findings only from numbers computed in the included data file.
15. Added limitations and a short interview explanation so the work can be defended honestly.

## Findings and recommendations

### Finding 1: Studio leads on total value

It contributes 4.92 crore INR, which is 23.8% of the total across 3,840 records.

Recommendation: Protect the drivers behind this category first, because small percentage gains here move the overall number most.

### Finding 2: Studio has the strongest outcome rate

Its enquiry converted rate is 39.1%, against 28.5% for 2 BHK.

Recommendation: Study what differs in process, mix and timing before copying the playbook to weaker categories.

### Finding 3: Gurugram is the largest segment

It accounts for 17.2% of total value.

Recommendation: Segment level targets should reflect this weight instead of treating every segment as equal.

### Finding 4: Peak month was July 2025

Monthly value reached 1.85 crore INR in that month.

Recommendation: Check whether seasonality, campaigns or supply explain the peak before forecasting it forward.

### Finding 5: Average value sits above the median

Mean is 53,833 INR and median is 51,053 INR, so larger records pull the average up.

Recommendation: Report median beside mean in reviews so a few large records do not hide the typical experience.

### Finding 6: Secondary metric moves with value, correlation 0.37

Average days listed is 45.3 across the dataset.

Recommendation: Treat this as association only. Test changes on a small cohort before claiming cause and effect.

### Finding 7: Overall outcome rate is 32.1%

Average rating is 3.95 out of 5 in the synthetic records.

Recommendation: Set the next improvement target from the best category rate, then track weekly with the same definition.

## Files

| File | Purpose |
|---|---|
| README.md | Project file described in the run section |
| dashboard.png | Project file described in the run section |
| data/nobroker_rentals_powerbi_cleaned.csv | Project file described in the run section |
| linkedin_draft.md | Project file described in the run section |
| DAX_measures.dax | Project file described in the run section |

## How to run or recreate

1. Open the cleaned CSV in the data folder and confirm the column names.
2. Recreate the KPI cards from the key insights table definitions.
3. Build the category bar chart, monthly trend, outcome rate chart and scatter view in that order.
4. Apply the colour theme and the Palatino style book serif font family used on dashboard.png.
5. For SQL files, load the CSV into a table named records and run queries in order.
6. For Excel files, start on the Summary sheet, then inspect Data and Formulas Used.
7. For the Docker project, run docker compose up from the project folder, then open localhost port 8501.
8. Containers were not claimed as run during creation. The compose file is provided for local verification.

## Skills demonstrated

1. Business question framing for real estate analytics.
2. Data cleaning and typed CSV preparation.
3. Aggregation by category, segment and month.
4. KPI definition with mean, median, share and outcome rate.
5. Correlation reading with honest causation limits.
6. Dashboard storytelling with colour, hierarchy and a distinct font.
7. Tool specific work in Power BI.
8. Recommendation writing tied to computed evidence.

## What I learned

1. Averages need medians beside them when large records skew the mean.
2. Category rank changes when volume, value and outcome rate are read together.
3. Monthly peaks need a seasonality check before they become forecasts.
4. A dashboard reads faster when KPI cards answer scale before charts explain mix.
5. Honest synthetic data labelling keeps a learning portfolio credible in interviews.

## Limitations

1. Synthetic data cannot prove real customer or company behaviour.
2. No cost, margin or competitor data is included, so profit conclusions are out of scope.
3. Correlation in this file does not establish cause and effect.
4. Category effects were built into generation, so real data may rank categories differently.
5. The next version should use a public dataset with a cited source and refresh the findings.

## Sixty second interview explanation

I built this real estate project to answer one question: Which city and home size combinations convert enquiries before listings go stale?
I prepared 3,840 clearly labelled synthetic records, cleaned them into one typed table,
then compared category, segment and monthly views. The headline result is that
Studio contributes 23.8% of total value, while
Studio reaches a 39.1% outcome rate.
I used Power BI for the analysis layer and designed the dashboard in Palatino style book serif
so the story is readable in under a minute. My recommendation is to protect the
leading category, learn from the best outcome rate, and test changes on a small
cohort before scaling, because correlation here is not proof of causation.

## Author

Arijit Majumder, fresher Data Analyst. Strongest tools: Power BI, Advanced Excel and SQL.
