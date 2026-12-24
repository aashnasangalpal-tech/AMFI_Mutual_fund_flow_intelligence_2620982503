# Mutual Fund Flow Intelligence (AMFI)

Analysis of investor money flows in India's open-ended mutual funds, **April 2024 – November 2026** (32 months, ₹ crore).

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/10QsgLrzLxcrStx1TcigyGz9bjA3hjNXG)
[![Google Docs](https://img.shields.io/badge/Live_Capstone-Google_Docs-00a887?style=flat&logo=googledocs)](https://docs.google.com/document/d/1EZ20MrM7MKpy0JgH6cU3BTZ1zekeyX1cb82lSIEU-A4/edit?usp=sharing)


## Objective
Assets under management (AUM) alone do not show how much new money investors bring in. This project separates **net investor flows** from **other changes** (mainly market movement) and compares fund groups and categories.

## Key findings
- Industry AUM grew **55.67%**, from ₹56.99 lakh crore to ₹88.72 lakh crore.
- Net flows explain about **58.1%** of the AUM increase.
- Equity received the largest net flow (**47.3%** of the total), with inflows in all 32 months.
- Top category: **Liquid Fund** (₹2,65,220 crore net inflow).
- Weakest category: **Banking and PSU Debt Fund** (₹25,401 crore net outflow).

## Dashboard
![Finance dashboard](dashboard_1.png)
![Finance dashboard](portfolio_dashboard_seaborn_1.png)
## Workflow
1. Load the monthly AMFI Excel reports
2. Extract category-level inflows, redemptions, net flows and AUM
3. Align category names that changed over time
4. Check data quality and reconcile with AMFI's printed totals
5. Clean, analyse and visualise
6. Verify results and draw recommendations

**Formulas**
- Net flow = Inflow − Redemption
- Other change = Change in month-end AUM − Net flow

## Dataset
Source: AMFI monthly reports. The reviewed file, `amfi_reviewed.csv`, has 1,276 rows, 46 categories and 6 groups.

| Column | Meaning |
|---|---|
| `month` | Report month (YYYY-MM) |
| `group` | Fund group |
| `category` | Fund category |
| `inflow_cr` | Money invested |
| `redemption_cr` | Money withdrawn |
| `net_flow_cr` | Inflow minus redemption |
| `aum_cr` | Month-end AUM |

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, Google Colab, GitHub

## How to run
1. Open the notebook using the Colab badge above.
2. Select **Runtime → Run all**.

The notebook downloads the monthly reports from [this data repository](https://github.com/AdityaPrakashvs/amfi-mutual-fund-flow-intelligence).

## Limitations
- Measures money flows, not fund returns or NAV performance.
- "Other change" includes market movement, reclassifications and adjustments.
- The 2026–27 financial year covers only April to November 2026.
- Not investment advice.

## Team (Group 3)
Aditya Prakash, Amit Narayan Dubey, Ayush Tripathi, **Aashna Sangal Pal**, Jiya, Manya Vig

MBA Applied Finance, Chitkara Business School

## AI assistance
Generative AI (Gemini) was used to help plan, code and refine the project.
