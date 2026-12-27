Workora Data Analytics — Task 2: Zephyrlink Fibre Customer Churn Analysis

Customer churn, revenue impact, and retention analysis for Zephyrlink Fibre (5,000 customer accounts as of 30 November 2026), completed using Python (pandas, matplotlib), Excel, and a structured executive report.

Key Metrics Summary


Metric	Value	Notes
Total Customers Analyzed
	5,000	3,943 active and 1,057 churned as of 30 Nov 2026
Overall Churn Rate
	21.1%	1,057 churned out of 5,000 total accounts
Monthly Churn Rate (12-Mo Avg)
	1.80%	646 churned across 35,831 active customer-months (Dec 2025 – Nov 2026)
Monthly Recurring Revenue (MRR)
	₹37,59,785	Active subscriber revenue as of 30 Nov 2026
MRR Lost (12 Months)
	₹6,40,954	Lost monthly revenue from Dec 2025 to Nov 2026
Average Revenue Per User (ARPU)
	₹953.53	₹37,59,785 ÷ 3,943 active customers
Estimated CLV (60% Gross Margin)
	₹31,733	Based on 55.5 months expected customer lifetime

Key Metrics SummaryExport to Sheets

Key Findings

• Contract Type Drives the Largest Gap: Month-to-month subscribers churn at 30.5% (n = 2,769), compared to 11.8% for one-year contracts (n = 1,378) and 6.0% for two-year contracts (n = 853).
• Early Tenure Is the Highest-Risk Window: Churn peaks at 31.3% during the first 0–6 months (n = 1,954), falling steadily to 6.9% among customers with 25+ months of tenure (n = 619).
• Manual Billing Compounds Churn Risk: Customers paying manually via Cash at store or Net banking leave at noticeably higher rates than UPI AutoPay (19.2%) and Credit card (18.7%) users, reaching 37.9% among month-to-month cash-at-store accounts.

Repository Contents

• 4-churn-starter.ipynb — Complete Python analysis notebook covering data validation checks, monthly churn and MRR/ARPU/CLV calculations, group breakdowns, bar charts, a tenure box plot, and a contract-by-payment heatmap.
• 2-churn-workbook.xlsx — Excel workbook containing customer data, COUNTIF/COUNTIFS group churn tables, 12-month churn tracking, and dynamic CLV formulas.
• 3-churn-report-template.docx — Executive report summarizing methodology, key metrics, visual findings, actionable retention recommendations, and analytical limitations.
• zephyrlink_customers_nov2026.csv — Cleaned 5,000-customer dataset used for the analysis.
• 1-churn-metrics-guide.pdf & START-HERE.txt — Task reference guide and metric definitions.

Tools Used

• Python: pandas, numpy, matplotlib
• Spreadsheets & Reporting: Microsoft Excel, Microsoft Word

AUTHOR:
SONALI SATISH PARAMSHETTY
