# statista-data-engineering-case-study
“Case study for Statista "
# Statista – Data Engineering Case Study

This repository contains the complete solution for the Working Student Data Engineering case study.  
The goal of this project was to build a structured, clean dataset using raw financial data from SimFin, following the requirements provided by Statista.

##  Repository Contents

### 1.Final Dataset
- `statista_final_dataset.csv`  
  Cleaned and fully processed dataset containing:
  - 500 unique companies  
  - Most recent 3 fiscal years  
  - Revenue, currency unit, and selected KPIs  
  - Company metadata (country, industry, ticker)

### 2. Technical Report
- `Statista_Case_Study_Report.pdf` *(or DOCX)*  
  A detailed explanation of the full workflow including:
  - Data extraction  
  - Cleaning  
  - Merging  
  - Filtering  
  - KPI selection  
  - Quality checks  




##  KPIs Included

The final dataset includes the following financial metrics:

- Revenue  
- Net Income  
- Total Assets  
- Total Liabilities  
- Operating Cash Flow (Net Cash from Operating Activities)

These KPIs provide a comprehensive overview of each company’s performance.

---

##  Tools Used

- Python  
- pandas  
- Google Colab  
- SimFin Public Financial Datasets  
- GitHub  

---

##  Summary of Workflow

1. Extracted and organized multiple ZIP datasets from SimFin  
2. Loaded all CSV files using pandas  
3. Cleaned and standardized schema across markets  
4. Merged income, balance sheet, and cashflow data  
5. Added company metadata  
6. Kept only the 3 most recent fiscal years per company  
7. Combined Germany and USA datasets  
8. Randomly sampled 500 companies  
9. Performed data quality checks  
10. Exported final structured dataset for analysis

---



Prepared by: **Aanchal Kamlesh Palrecha**  
For: Statista – Working Student Data Engineering  
