# Power BI Build Guide - Banking & Loan Portfolio Risk Analytics

Data folder: `PowerBI_Data` (7 CSVs). Report: `Banking_Loan_Portfolio_Risk_Report.pdf`.

**Update:** the finished dashboard is `Banking_Loan_Dashboard.pbix` (9 report pages + drill-through page + tooltip page, data already loaded). This guide remains the reference for the design and the DAX. Differences from the plan below: the optional State Detail page was not built, and Geography uses a treemap instead of a filled map because map visuals are disabled in this Power BI Desktop install (File > Options > Security).

## 1. Load and model

1. Home > Get data > Text/CSV: load all 7 files. In Power Query set types:
   - `Fact_Loans[Issue_Date]`, `Fact_Loans[Last_Payment_Date]`, `Fact_Applications[Application_Month]`, `Dim_Date[Date]` = **Date**
   - All amount columns (`*_Amount`, `Repaid_Principal`, `Outstanding_Principal`, `Principal_Due`, `Net_Loss`, `Net_Profit`, `Interest_Income`, `Late_Fee_Income`, `Annual_Income`) = **Fixed decimal**
   - `Is_*` flags, `Application_Count` = **Whole number**
2. File > Options > Current file > Data load: turn **off** "Auto date/time".
3. Select `Dim_Date` > Table tools > **Mark as date table** (column `Date`).
4. Model view relationships (all one-to-many, single direction, dimension -> fact):

| From (one) | To (many) | Active |
|---|---|---|
| Dim_Date[Date] | Fact_Loans[Issue_Date] | Yes |
| Dim_Date[Date] | Fact_Loans[Last_Payment_Date] | **No** (inactive) |
| Dim_Date[Date] | Fact_Applications[Application_Month] | Yes |
| Dim_State[State_Code] | Fact_Loans[State_Code] | Yes |
| Dim_State[State_Code] | Fact_Applications[State_Code] | Yes |
| Dim_Purpose[Purpose] | Fact_Loans[Purpose] | Yes |
| Dim_Risk_Tier[Risk_Tier] | Fact_Loans[Risk_Tier] | Yes |
| Dim_Status[Status_Group] | Fact_Loans[Status_Group] | Yes |

5. Hide the key columns in the fact tables from Report view (State_Code, Purpose, Risk_Tier, Status_Group, Issue_Date) so slicers use the dimension columns.

## 2. Sort-order fixes (do these first, or axes sort alphabetically)

Month name: `Dim_Date[Month_Name]` > Sort by column > `Month_Number`. `Dim_Status[Status_Group]` > sort by `Status_Order`. `Dim_Risk_Tier[Risk_Tier]` > sort by `Risk_Tier_Order`.

Add these calculated columns in `Fact_Loans`, then set "Sort by column" on the text column:

```DAX
Income Band Order = SWITCH(Fact_Loans[Income_Band], "Under 40K",1, "40-60K",2, "60-80K",3, "80-100K",4, "100-150K",5, "150K+",6, 99)
Loan Size Order   = SWITCH(Fact_Loans[Loan_Size_Band], "Under 5K",1, "5-10K",2, "10-20K",3, "20-30K",4, "30K+",5, 99)
Emp Length Order  = SWITCH(Fact_Loans[Emp_Length_Group], "Less than 1 yr",1, "1-3 yrs",2, "4-6 yrs",3, "7-9 yrs",4, "10+ yrs",5, 6)
DTI Band Order    = SWITCH(Fact_Loans[DTI_Band], "0-10",1, "10-20",2, "20-30",3, "30-40",4, "40+",5, 99)
Score Band Order  = SWITCH(Fact_Loans[Credit_Score_Band], "Below 600",1, "600-639",2, "640-679",3, "680-719",4, "720-759",5, "760+",6, 99)
```

`Fact_Applications` has the same band columns (`Emp_Length_Group`, `Credit_Score_Band`, `DTI_Band`); add matching order columns there too (extra value "Not Provided" = last).

Hierarchies: **Date** (Dim_Date: Year > Quarter > Month_Name), **Geography** (Dim_State: Region > State_Name), **Purpose** (Dim_Purpose: Purpose_Group > Purpose).
Set `Dim_State[State_Name]` data category = **State or Province** for maps.

## 3. DAX measures

Create a blank table `_Measures` (Enter data) and put all measures in it.

```DAX
-- Applications
Total Applications    = SUM(Fact_Applications[Application_Count])
Approved Applications = CALCULATE([Total Applications], Fact_Applications[Decision] = "Approved")
Rejected Applications = CALCULATE([Total Applications], Fact_Applications[Decision] = "Rejected")
Approval Rate         = DIVIDE([Approved Applications], [Total Applications])
Rejection Rate        = DIVIDE([Rejected Applications], [Total Applications])
Requested Amount      = SUM(Fact_Applications[Requested_Amount])

-- Amounts (keep these separate on the dashboard)
Total Loans           = COUNTROWS(Fact_Loans)
Approved Amount       = SUM(Fact_Loans[Approved_Amount])
Disbursed Amount      = SUM(Fact_Loans[Disbursed_Amount])
Repaid Principal      = SUM(Fact_Loans[Repaid_Principal])
Outstanding Amount    = SUM(Fact_Loans[Outstanding_Principal])
Defaulted Amount      = SUM(Fact_Loans[Defaulted_Amount])
Recovered Amount      = SUM(Fact_Loans[Recovered_Amount])
Net Loss              = SUM(Fact_Loans[Net_Loss])
Interest Income       = SUM(Fact_Loans[Interest_Income])
Late Fee Income       = SUM(Fact_Loans[Late_Fee_Income])
Net Profit            = [Interest Income] + [Late Fee Income] - [Net Loss]
Net Return            = DIVIDE([Net Profit], [Disbursed Amount])

-- Risk and repayment
Defaulted Loans       = SUM(Fact_Loans[Is_Default])
Default Rate          = DIVIDE([Defaulted Loans], [Total Loans])
NPL Rate              = DIVIDE(SUM(Fact_Loans[Is_NPL]), [Total Loans])
Late Rate             = DIVIDE(SUM(Fact_Loans[Is_Late]), [Total Loans])
Resolved Default Rate = DIVIDE(
    CALCULATE([Total Loans], Fact_Loans[Status_Group] = "Defaulted"),
    CALCULATE([Total Loans], Fact_Loans[Status_Group] IN {"Repaid", "Defaulted"}))
Repayment Rate        = DIVIDE(SUM(Fact_Loans[Repaid_Principal]), SUM(Fact_Loans[Principal_Due]))
On-Time Rate          = DIVIDE(SUM(Fact_Loans[Is_Repaid]) + SUM(Fact_Loans[Is_Current]), [Total Loans])
Loss to Income Ratio  = DIVIDE([Net Loss], [Interest Income])

-- Averages
Avg Loan Amount       = AVERAGE(Fact_Loans[Approved_Amount])
Avg Credit Score      = AVERAGE(Fact_Loans[Credit_Score])
Avg Tenure (Months)   = AVERAGE(Fact_Loans[Term_Months])
Avg Interest Rate     = AVERAGE(Fact_Loans[Interest_Rate]) / 100
Avg DTI               = AVERAGE(Fact_Loans[DTI])

-- Concentration
Share of Disbursed    = DIVIDE([Disbursed Amount], CALCULATE([Disbursed Amount], ALLSELECTED(Fact_Loans)))

-- Dynamic titles / helper
Default Rate vs Portfolio = [Default Rate] - CALCULATE([Default Rate], ALLSELECTED(Fact_Loans))
Repayment Trend (by last payment) = CALCULATE([Repaid Principal], USERELATIONSHIP(Dim_Date[Date], Fact_Loans[Last_Payment_Date]))
```

Formats: rates as % (1 decimal), amounts as `$#,0.0,,"M"` (millions) or `$#,0.00,,,"B"` for billions, Avg Credit Score whole number.

Check values against the report after loading: Total Applications 4,020,875; Approval Rate 21.0%; Disbursed $12.62B; Default Rate 17.4%; Net Profit $1.33B.

## 4. Page plan (10 pages, 15 visuals in total)

Theme: navy `#1B3A5C` headers, blue `#3B7DBF`, green `#2E8B6A` good, amber `#D68910` watch, red `#C0392B` bad. White canvas, light-grey cards, Segoe UI. Put a navy title band and the same slicer strip (Year, Region, Purpose, Risk Tier) on every page; use Sync slicers.

| # | Page | Visuals |
|---|---|---|
| 1 | **Executive Overview** | 8 KPI cards (Applications, Approval Rate, Disbursed, Outstanding, Default Rate, NPL Rate, Interest Income, Net Profit); line chart Disbursed by month; funnel of Approved > Disbursed > Repaid > Outstanding > Defaulted amounts |
| 2 | **Applications & Approvals** | Cards (Total Apps, Approval Rate, Rejection Rate); clustered column Approved vs Rejected by month (Fact_Applications); bar chart Approval Rate by DTI band; table Approval Rate by employment group |
| 3 | **Customer Segmentation** | Column chart Avg Loan by Income band; scatter Annual_Income vs Disbursed Amount (average, by Income band); bar Default Rate by Home_Ownership; matrix Income band x Emp length with Default Rate |
| 4 | **Credit Score & Risk** | Column Default Rate by Credit_Score_Band; column Default Rate by DTI_Band; Risk_Tier donut (Disbursed share); heat-map matrix Score band x DTI band (Default Rate, conditional colours) |
| 5 | **Repayment & Outstanding** | Cards (Repayment Rate, On-Time Rate, Outstanding); stacked bar Status_Group count by Purpose (100%); bar Outstanding by Purpose; line Repayment Trend (by last payment) |
| 6 | **Interest Income & Profit** | Bar Interest Income by Purpose; column Interest vs Net Loss by Grade (clustered); line Net Return by Grade; card Net Profit, Net Return |
| 7 | **Geographic Analysis** | Filled map State_Name sized by Disbursed, coloured by Default Rate; bar Top 10 states by Disbursed; table State / Region with Default Rate |
| 8 | **Default Analysis** | Cards (Default Rate, Resolved Default Rate, Defaulted Amount, Net Loss); column Default Rate by Term; Default Rate by Loan_Size_Band; decomposition tree on Defaulted Amount (Grade > Purpose > State) |
| 9 | **Portfolio Concentration** | Treemap Disbursed by Purpose; bar Share of Disbursed by Grade; bar Share by State (top 10); text box with HHI note (Purpose 0.45, Grade 0.21, State 0.05) |
| 10 | **Loan Category Detail** (drill-through) | Drill-through on `Dim_Purpose[Purpose]`: cards for the selected purpose; Default Rate by Grade; Disbursed by year; table of top 10 states |

Optional page 11: **State Detail** drill-through on `Dim_State[State_Name]`.

## 5. Dashboard quality checklist (from the assignment)

- **Slicers:** Year (`Dim_Date[Year]`, dropdown), Region, Purpose, Risk_Tier, Grade, Term_Months. Sync Year/Region/Purpose/Risk Tier across pages 1-9.
- **Drill-down:** turn on drill mode in the visual header for the Date hierarchy (line charts), Geography hierarchy (bar/map) and Purpose hierarchy.
- **Drill-through:** page 10 (Purpose) and page 11 (State). Add the field to the drill-through well on the page; right-click a bar elsewhere > Drill through.
- **Conditional formatting:**
  - Default Rate columns/cards: Format > Colors > Rules - green below 12%, amber 12-20%, red above 20%.
  - Matrix cells (page 4): Background colour > Gradient, min green, centre amber, max red on Default Rate.
  - Data bars on Disbursed Amount in tables.
- **Tooltips:** create a hidden page "Tooltip" (Page settings > Allow use as tooltip, size Tooltip) with cards for Total Loans, Disbursed, Default Rate, Net Return and a small column of Default Rate by Grade. Assign it to charts on pages 4, 6, 7.
- **Chart choice:** lines for time trends, columns for categories, bars for ranked lists, treemap/donut only for shares, scatter for relationships, map for geography.
- **Amount clarity:** page 1 funnel and page 5 cards show Approved, Disbursed, Repaid, Outstanding, Defaulted amounts separately, as the assignment requires.

## 6. Reading notes to put on the dashboard

- Net Profit and Net Return are cumulative and before funding/servicing costs.
- Rejected applications lack reliable score, DTI and employment data after 2013 (show a footnote on page 2).
- Default Rate counts Default and Charged Off over all loans; 2015 cohorts are still maturing (footnote on trend visuals).

## 7. Finish

1. Save as `Banking_Loan_Portfolio_Dashboard.pbix` in the project folder.
2. Take one screenshot per page (View > Fit to page) and send them to me; I can embed them in the PDF report.
