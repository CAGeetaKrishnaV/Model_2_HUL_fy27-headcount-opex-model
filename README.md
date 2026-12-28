# Model_2_HUL_fy27-headcount-opex-model

A six-tab Excel model and Power BI dashboard for a headcount and operating expense (OpEx) plan for Hindustan Unilever (HUL), FY27 (April 2026 to March 2027). It compares the Latest Estimate (LE) with the locked Annual Operating Plan (AOP), in ₹ Crore.

> **Basis:** built on HUL public disclosures and labelled assumptions. It is not HUL internal data. Placeholders are marked in the model and listed under [Limitations and placeholders](#limitations-and-placeholders).

## Business question

1. Where does the FY27 OpEx gap against AOP come from?
2. How much of the gap is payroll, and how much is non-payroll?
3. How sensitive is OpEx to the revenue scenario?

## Headline results

| Measure | AOP | LE | Variance (LE − AOP) |
|---|---|---|---|
| Total OpEx (₹ Cr) | −11,915 | −12,200 | −285 (2.4% above AOP) |
| Payroll (₹ Cr) | −3,223 | −3,257 | −34 (1.0% above AOP) |
| Non-payroll (₹ Cr) | −8,692 | −8,943 | −252 |
| Ending FTE | 17,477 | 17,477 | 0 |

- Headcount is flat at 17,477 all year. Hires match exits (1,899 each), so net new hires are zero by design.
- OpEx grows 6.2% year on year, against LE revenue growth of 11.4%.
- The largest drivers are carriage and freight (−157) and royalty (−84).
<img width="1836" height="702" alt="image" src="https://github.com/user-attachments/assets/79204171-a7b1-45f5-97f6-4b5aadde2e50" />


## Power BI dashboard

The dashboard has two pages, built on a single fact table.

### Summary

<img width="1512" height="932" alt="image" src="https://github.com/user-attachments/assets/1f15471c-69ea-479b-82ff-6b74e5b7433b" />


Cards for AOP, LE, variance and average FTE, the AOP and LE trend by quarter, payroll by department, non-payroll by cost line, and average headcount by department and quarter. An Actual/Forecast slicer filters all visuals.

### Driver

<img width="1516" height="861" alt="image" src="https://github.com/user-attachments/assets/7f920e44-11cc-4b67-b744-86a64c1ecaaf" />


A variance table and bar chart by cost line, a treemap of LE spend mix, and a waterfall from zero to the total variance.

### DAX measures

Spend is negative for costs. Variance is LE − AOP, so a negative figure is an overspend.

```dax
AOP Spend = CALCULATE(SUM(Fact_OpEx[Spend_Cr]), Fact_OpEx[Version] = "AOP")

LE Spend = CALCULATE(SUM(Fact_OpEx[Spend_Cr]), Fact_OpEx[Version] = "LE")

Variance = CALCULATE(SUM(Fact_OpEx[Variance_Cr]), Fact_OpEx[Version] = "LE")

Payroll LE = CALCULATE(SUM(Fact_OpEx[Spend_Cr]), Fact_OpEx[Version] = "LE", Fact_OpEx[Cost_Category] = "Payroll")

Non-Payroll LE = CALCULATE(SUM(Fact_OpEx[Spend_Cr]), KEEPFILTERS(Fact_OpEx[Version] = "LE"), Fact_OpEx[Cost_Category] <> "Payroll")

Avg FTE LE = DIVIDE(CALCULATE(SUM(Fact_OpEx[FTE]), Fact_OpEx[Version] = "LE"), 12)

Avg FTE AOP = DIVIDE(CALCULATE(SUM(Fact_OpEx[FTE]), Fact_OpEx[Version] = "AOP"), 12)

Avg FTE Variance = [Avg FTE LE] - [Avg FTE AOP]

LE Spend Abs = ABS([LE Spend])

Payroll LE Abs = ABS([Payroll LE])
```

FTE repeats in each month, so the average divides by 12.

## Scenarios and sensitivity

The scenario switch is on the **Control** tab, cell D36: 1 = Upside, 2 = Base, 3 = Downside. The switch drives LE only. AOP is locked at the Base case, so the variance changes with the scenario.

| Scenario | LE revenue (₹ Cr) | LE OpEx (₹ Cr) | Variance vs AOP (₹ Cr) | Non-payroll variance (₹ Cr) |
|---|---|---|---|---|
| Upside | 72,800 | −12,252 | −337 | −304 |
| Base | 71,808 | −12,200 | −285 | −252 |
| Downside | 70,391 | −12,126 | −211 | −178 |

- **Payroll** is −3,257 in every case. It is driven by headcount and the calibrated cost base, not by revenue.
- **Non-payroll** moves with revenue, because freight and royalty are set as a share of LE revenue: carriage 3.42% and royalty 1.82%.
- **Rule of thumb:** about ₹5.2 Cr of OpEx for every ₹100 Cr of revenue.

**Not yet tested:** headcount, attrition and merit sensitivities. These will need separate runs before any figures are published.

<img width="1047" height="230" alt="image" src="https://github.com/user-attachments/assets/0bfbdf72-1558-48bc-935c-1ed41190401d" />


## Model structure

Tabs are listed in flow order.

| Tab | Purpose |
|---|---|
| Cover | Purpose, basis of preparation and navigation |
| Control | Scenario switch and key settings |
| P_KPI_Dashboard | Headline KPIs, department summary and management commentary |
| I_Model 1_Revenue Inputs | Revenue inputs from Model 1: AOP, LE by quarter and month, FY26 base |
| I_Drivers | Department baseline, cost-to-company, benefit and merit rates, attrition, and non-payroll drivers |
| C_Hiring_Plan | Monthly exits, hires and ending headcount |
| C_Monthly_Payroll_OpEx | Monthly calculation of payroll and non-payroll OpEx for AOP and LE, and the variance |
| P_PowerBI_Export | Flat export of 360 rows (180 AOP + 180 LE) that feeds Power BI |
| Model Audit | Live checks and Excel function notes |

## Method

- **LE** = H1 published actuals plus H2 forecast.
- **AOP** is a locked copy of the FY27 baseline drivers. It is not an independent HUL budget.
- **Calibration:** the FY26 people-cost anchor is ₹3,175 Cr. The raw bottom-up figure is ₹4,352 Cr, so a single factor of 0.7295 (3,175 / 4,352.2) is applied to cost-to-company.
- **Attrition:** blended at 10.87%, weighted by headcount: (7,191 × 18.4% + 10,286 × 5.6%) / 17,477.
- **Benefits and provident fund:** 7.6% of cost (45% of basic × (12% PF + 4.81% gratuity)).
- **Bonus:** 8.33%, a simplified assumption.
- **Merit:** 6.08% from January 2027, based on the median remuneration increase in the Directors' Report.
- **Revenue base:** FY26 revenue from operations of ₹64,468 Cr, net of trade discounts and GST. Other income is excluded.
- **Quarterly phasing:** published H1 quarters are used for benefits and other expenses (Q1 and Q2).

## Data sources

- HUL Annual Report FY26: Directors' Report (median remuneration, p.105), CSR calculation (p.124), and Business Responsibility and Sustainability Report (BRSR), section IV (permanent employees, p.20; attrition, p.22).
- HUL Q1 and Q2 FY27 results: employee benefits and other expenses.
- Model 1 (rolling forecast and price-volume-mix): revenue inputs for AOP and LE.

## Controls and audit

The **Model Audit** tab runs 20 live checks, including:

- calibration and headcount roll-forward checks
- monthly totals against annual totals
- the LE OpEx total against the Power BI export
- the variance against LE − AOP
- a sign check on all cost cells

The summary cell (D7) reads "✔ All checks passed" when every check passes.

<img width="1092" height="497" alt="image" src="https://github.com/user-attachments/assets/9f6e82e6-dde6-4029-b5bb-aa0d9a7f2fcb" />


## Limitations and placeholders

- **H1 headcount is a plan proxy.** HUL does not publish monthly headcount, so monthly FTE for H1 is labelled as a proxy.
- **AOP is a frozen copy** of the forecast drivers, not an independent HUL budget.
- **Cost-to-company placeholders:** Research and Development and Corporate G&A use ₹26.4 lakh per FTE, a placeholder that has not been sourced.
- **Miscellaneous expenses (₹2,126 Cr)** is a placeholder until the Note 35 footnote is sourced.
- **Bonus rate (8.33%)** is a simplification.
- **Power BI** shows the Base case only. It does not switch scenarios.
- **Scenario sensitivity** covers revenue only. Headcount, attrition and merit are not yet tested.

## How to use

1. Open the Excel file.
2. Choose the scenario on **Control** D36. AOP stays fixed.
3. Check **Model Audit** D7 reads "✔ All checks passed".
4. For the dashboard: open the Power BI file, then go to **Transform data** and refresh the source if the Excel file changes.

**Requirements:** Excel 2021 or Microsoft 365 (the model uses XLOOKUP), and Power BI Desktop.

## Author

CA Geeta Krishna V · [LinkedIn](https://www.linkedin.com/in/cageetakrishnav/) · cageetakrishna@gmail.com
