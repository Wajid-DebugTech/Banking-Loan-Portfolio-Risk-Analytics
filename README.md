# Banking & Loan Portfolio Risk Analytics

Business Analyst assignment (Debug Tech Team): an interactive Power BI dashboard, analysis notebook and written report on loan applications, approvals, disbursements, repayments, outstanding balances, credit risk and defaults.

**Authors:** Sumayya Jabeen, Hurmath Jabeen

## Dataset
LendingClub accepted and rejected loan data (Kaggle: [wordsforthewise/lending-club](https://www.kaggle.com/datasets/wordsforthewise/lending-club)).
Analysis window: loans issued and applications received 2012-2015 (844,894 loans, 4,020,875 applications).

## Headline results
| KPI | Value |
|---|---|
| Total applications | 4,020,875 |
| Approval rate / rejection rate | 21.0% / 79.0% |
| Disbursed amount | $12.62B |
| Repaid principal | $10.75B |
| Outstanding amount | $0.35B |
| Defaulted amount / net loss after recoveries | $1.53B / $1.34B |
| Interest income | $2.67B |
| Default rate / NPL rate | 17.4% / 17.6% |

Key findings: default risk rises sharply with loan grade (5.5% to 43.7%), lower credit score, higher debt-to-income ratio and 60-month terms (25.0% vs 14.0%); debt consolidation and credit-card refinancing make up about 87% of the portfolio; geography is well diversified.

## Repository contents
| Item | Description |
|---|---|
| `Banking_Loan_Dashboard.pbix` | Power BI dashboard: 9 report pages, a drill-through page and a tooltip page |
| `Banking_Loan_Portfolio_Risk_Report.pdf` | Full report: problem statement, data source, cleaning, data model, KPI definitions, findings, executive summary, recommendations, dashboard screenshots |
| `Banking_Loan_Portfolio_Analysis.ipynb` | Jupyter notebook: cleaning, transformation, risk segmentation, analysis and CSV export |
| `PowerBI_Data/` | Tables used by the dashboard (star schema) |
| `PowerBI_Build_Guide.md` | Data model, relationships, DAX measures and page design |

`Fact_Loans.csv` (237 MB) is too large for GitHub and is not included. The `.pbix` already contains the data; to regenerate the file, download the dataset above and run the notebook.

## Method in brief
- **Data model:** star schema with `Fact_Loans`, `Fact_Applications` and dimensions for date, state, purpose, risk tier and loan status.
- **Risk tiers:** Low / Medium / High from credit score, debt-to-income ratio, delinquencies, revolving utilisation and public records. The loan outcome is not used, and observed default rates were 13.2% / 20.3% / 25.1%.
- **Limitations:** no age field or monthly repayment ledger in the data; rejected applications lack reliable credit scores after 2013; profit and return figures are cumulative and exclude funding costs. Details are in the report.
