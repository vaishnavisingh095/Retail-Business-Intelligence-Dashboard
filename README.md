# Retail Business Intelligence Dashboard

### End-to-End Business Analytics & Customer Intelligence Case Study

Using Python and Power BI to investigate customer profitability, regional performance, discount strategy, and customer behaviour.

## Dashboard Preview

### Executive Overview
![Executive overview](dashboard/screenshots/overview.png)

### Furniture Profitability Analysis
![Furniture profitability analysis](dashboard/screenshots/furniture_deep_dive.png)

### Regional Performance Analysis
![Regional performance analysis](dashboard/screenshots/regional_analysis.png)

### Customer Behaviour & Cohort Analysis
![Customer cohort analysis](dashboard/screenshots/cohort_analysis.png)

## Project at a Glance

| | |
|---|---|
| **Industry** | Retail |
| **Project Type** | Business Intelligence & Customer Analytics |
| **Dataset** | Sample Superstore |
| **Time Period** | 2014–2017 |
| **Orders** | 5,009 distinct orders |
| **Line Items** | 9,994 rows |
| **Customers** | 793 |
| **Tools** | Python, Pandas, NumPy, Matplotlib, Power BI, Jupyter Notebook |

## Business Problem

The initial analysis suggested that the Furniture category generated high sales but consistently low profitability. This raised a key question:

> Should the Furniture category be discontinued, or is another factor driving its poor performance?

This project investigates profitability at the customer level to identify the drivers behind the category-level result and develop data-supported recommendations.

## Objectives

- Clean and validate retail transaction data.
- Perform exploratory data analysis (EDA).
- Build a customer-level analytical dataset.
- Investigate customer purchasing behaviour and profitability.
- Analyze regional performance and discount strategy.
- Perform customer cohort analysis.
- Present findings through a Power BI dashboard.
- Develop actionable business recommendations.

## Workflow

```text
Raw Retail Dataset
        |
        v
Data Cleaning & Validation
        |
        v
Exploratory Data Analysis
        |
        v
Customer Feature Engineering
        |
        v
Customer & Regional Analysis
        |
        v
Business Investigation
        |
        v
Power BI Dashboard
        |
        v
Recommendations
```

## Repository Structure

```text
Retail-Business-Intelligence-Dashboard/
├── data/
│   ├── Sample_Superstore.csv
│   ├── customer_summary.csv
│   └── customer_summary_final.csv
├── notebooks/
│   ├── 01_Data_Exploration_and_Preparation.ipynb
│   └── 02_Customer_Analytics_and_Business_Investigation.ipynb
├── dashboard/
│   ├── Superstore.pbix.pdf
│   └── screenshots/
│       ├── overview.png
│       ├── furniture_deep_dive.png
│       ├── regional_analysis.png
│       └── cohort_analysis.png
├── charts/
│   └── sales_profit_boxplot.png
├── output/
│   └── customer_summary.csv
├── requirements.txt
└── README.md
```

## Business Questions

- Is Furniture actually an unprofitable category?
- Which customer groups generate the highest profitability?
- Why is the Central region underperforming?
- Does discounting improve customer value?
- Is business performance improving over time?

## Key Findings

### 1. Customer behaviour influences profitability
Customer-level analysis showed that multi-category customers generated substantially higher profits than customers purchasing from a single category.

### 2. Furniture was not the only driver of losses
Although Furniture appeared unprofitable at the transaction level, the analysis found that losses were concentrated among Furniture-only customers. Customers purchasing Furniture alongside Technology or Office Supplies remained more profitable.

### 3. Regional performance depends on customer mix
The Central region underperformed despite offering higher discounts. The analysis indicated that pricing strategy and customer composition were important factors to investigate.

### 4. Newer cohorts showed stronger average profitability
After accounting for customer observation periods, cohort analysis showed stronger average profitability among newer customer cohorts than earlier cohorts.

## Business Recommendations

- Encourage cross-category purchases through bundles and cross-selling.
- Review pricing for standalone Furniture purchases while evaluating bundle discounts.
- Reassess discount strategy in the Central region.
- Prioritize retention of high-value, multi-category customers.

## Power BI Dashboard

The dashboard presents the analysis across four views:

- **Executive Overview:** Business KPIs and key findings.
- **Furniture Profitability:** Customer profitability and purchasing behaviour.
- **Regional Performance:** Regional profitability and discount comparison.
- **Customer Behaviour & Cohorts:** Customer groups and cohort trends.

The repository currently includes a PDF dashboard export and dashboard screenshots. The editable Power BI `.pbix` file is not included.

## Skills Demonstrated

- **Business Analytics:** KPI analysis, customer analytics, pricing analysis, cohort analysis, business recommendations.
- **Data Analytics:** Data cleaning, EDA, feature engineering, customer-level aggregation, data visualization.
- **Tools:** Python, Pandas, NumPy, Matplotlib, Power BI, Jupyter Notebook, Git, GitHub.

## Deliverables

- Cleaned retail transaction data and customer-level datasets.
- Two Jupyter notebooks documenting the analysis.
- Power BI dashboard PDF export and screenshots.
- Business findings and strategic recommendations.

## Future Improvements

- Customer Lifetime Value (CLV) analysis.
- Predictive churn modelling.
- Price elasticity analysis.
- RFM segmentation.
- What-if pricing simulation.

## Author

**Vaishnavi Singh**  
Aspiring Business Analyst | Product Analyst | Data Analyst

- **GitHub:** [vaishnavisingh095](https://github.com/vaishnavisingh095)
- **LinkedIn:** [Vaishnavi Singh](https://www.linkedin.com/in/vaishnavisingh0/)

If you find this project useful, feel free to ⭐ the repository.
