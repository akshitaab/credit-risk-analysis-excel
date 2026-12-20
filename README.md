# Credit Risk Analysis (Excel)

## Objective
Analyse a loan portfolio to find which borrowers are most likely to default
and estimate the expected loss, using only Excel formulas.

## Dataset
German Credit dataset: 1,000 loans, 21 columns. 30% of loans defaulted.

## Tools
Excel (COUNTIF, COUNTIFS, SUMIF, INDEX/MATCH, IF, charts)

## Method
1. Cleaned the data and created a default flag (bad = 1, good = 0)
2. Calculated the overall default rate
3. Analysed default rate by credit history, age group and loan purpose
4. Estimated Expected Loss = PD x Loan Amount x LGD (LGD assumed 45%)
5. Grouped loans into Low / Medium / High risk bands
6. Built a dashboard with charts

## Key Findings
- Overall default rate is 30%
- Borrowers with [credit history] have the highest default rate at X%
- The High risk band holds X% of the total expected loss
- Total expected loss is X% of the portfolio

## Files
- Credit_Risk_Analysis.xlsx: full workbook
- dashboard.png: dashboard screenshot

## Limitations
PD is calculated on the same data it describes, and LGD is an assumption.
