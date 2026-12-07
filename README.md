# Recruitment Analytics Dashboard

An interactive recruitment analytics project built using **Microsoft Excel** and **Power BI**, using a synthetic dataset of 150 candidate records. The project explores recruitment funnel performance, hiring conversion, recruitment sources, departmental trends, and time-to-hire.

## Project Overview

The objective of this project is to demonstrate how HR data can be transformed into actionable insights that support recruitment operations and talent acquisition decision-making.

The analysis examines candidate progression across recruitment stages, compares hiring outcomes across departments and sourcing channels, and evaluates time-to-hire patterns.

**Dataset:** 150 synthetic candidate records  
**Departments:** Human Resources, Marketing, Sales, Technology  
**Tools:** Microsoft Excel, Power BI, DAX

## Project Objectives

- Analyse recruitment funnel performance and candidate drop-off.
- Compare applications and hires across departments.
- Evaluate recruitment source performance.
- Examine average time-to-hire.
- Develop interactive dashboards for recruitment monitoring.
- Translate findings into practical recruitment recommendations.

## Tools and Technologies

| Tool | Application |
|---|---|
| Microsoft Excel | Data analysis, PivotTables, PivotCharts, slicers and KPI calculations |
| Power BI | Interactive dashboard development and data visualisation |
| DAX | Recruitment measures and calculated metrics |
| Power Query | Data preparation and type validation |

## Key Findings

### Recruitment Funnel

| Recruitment Stage | Candidates |
|---|---:|
| Applications | 150 |
| Screened | 108 |
| Interviewed | 62 |
| Offers | 32 |
| Hires | 26 |

- Screening conversion: **72%**
- Interview conversion: **57.41%**
- Offer conversion: **51.61%**
- Offer-to-hire conversion: **81.25%**
- Overall application-to-hire conversion: **17.33%**

### Department Performance

| Department | Applications | Hires | Hire Conversion |
|---|---:|---:|---:|
| Human Resources | 38 | 5 | 13.16% |
| Marketing | 31 | 6 | 19.35% |
| Sales | 39 | 9 | 23.08% |
| Technology | 42 | 6 | 14.29% |

Sales recorded the highest application-to-hire conversion among the four departments.

### Recruitment Source Performance

| Source | Applications | Hires | Hire Conversion |
|---|---:|---:|---:|
| Company Careers Page | 30 | 9 | 30.00% |
| Employee Referral | 28 | 4 | 14.29% |
| Job Board | 25 | 4 | 16.00% |
| LinkedIn | 53 | 8 | 15.09% |
| University Portal | 14 | 1 | 7.14% |

LinkedIn generated the highest application volume, while the Company Careers Page recorded the highest application-to-hire conversion.

### Time-to-Hire

- Overall average time-to-hire: **22 days**
- Overall median time-to-hire: **21 days**
- Technology recorded the shortest departmental average at 19 days.
- Marketing recorded the longest departmental average at approximately 26.17 days.

## Dashboard Features

The project includes two interactive dashboards:

**Excel Dashboard**
- Recruitment KPI cards
- Applications versus hires by department
- Applications versus hires by recruitment source
- Average time-to-hire analysis
- Interactive slicers for department, source and experience level

**Power BI Dashboard**
- Recruitment KPI cards
- Recruitment funnel visualisation
- Department and source comparisons
- Time-to-hire analysis
- Interactive filtering by department, source and experience level


## Dashboard Previews

### Power BI Recruitment Dashboard

![Power BI Recruitment Dashboard](dashboard/Screenshots/PowerBI_Recruitment_Dashboard.png)

### Excel Recruitment Dashboard

![Excel Recruitment Dashboard](dashboard/Screenshots/Excel_Recruitment_Dashboard.png)

### Recruitment Funnel Analysis

![Recruitment Funnel](dashboard/Screenshots/Recruitment_funnel.png)

## Recommendations

1. Review the screening-to-interview transition to understand the largest proportional drop-off in the recruitment funnel.
2. Investigate the comparatively strong conversion recorded through the Company Careers Page.
3. Review departmental recruitment processes to identify differences in candidate progression.
4. Monitor time-to-hire by department to identify opportunities to improve recruitment efficiency.
5. Collect additional information, including rejection reasons, recruitment costs and post-hire performance, to strengthen future analysis.

## Methodology and Limitations

The project uses a synthetic dataset created for educational and portfolio purposes. It does not contain real candidate or employee information.

The analysis identifies descriptive patterns rather than causal relationships. Recruitment source conversion alone does not establish source quality or cost effectiveness. Similarly, candidate drop-off cannot be attributed to specific causes without rejection reasons or additional process data.

## Project Structure

```text
recruitment-analytics/
│
├── README.md
├── analysis/
│   └── Recruitment_Analytics_Findings_Recs.docx
├── dashboard/
│   ├── Recruitment_Analytics_Dashboard.pbix
│   └── Recruitment_Analytics_Excel_Dashboard.xlsx
├── data/
│   └── Recruitment_Analytics_Starter_Dataset.xlsx
└── documentation/
    ├── README.docx
    ├── Recruitment_Analytics_DAX_Reference.docx
    └── Recruitment_Analytics_Methodology.docx
```

## Skills Demonstrated

- Recruitment analytics
- Talent acquisition metrics
- HR data analysis
- Data visualisation
- Dashboard development
- Excel PivotTables and PivotCharts
- Power BI
- DAX measures
- Data validation
- Insight generation and recommendations

---

**Note:** This is an independent portfolio project using synthetic data. It is not based on confidential employer or candidate records.