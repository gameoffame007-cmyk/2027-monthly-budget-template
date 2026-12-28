# 2027 Monthly Budget Template

A simple structure for a monthly budget in Excel or Google Sheets: categories, a plan, what you really spent, and the difference. It solves the usual problem with home-made budgets, which is totals that look fine while one category quietly runs over.

## Preview

Part of the sample month in [`sample-2027-budget.csv`](sample-2027-budget.csv):

| Group | Category | Plan | Actual | Difference |
|---|---|---:|---:|---:|
| Income | Pay | 3,000 | 3,000 | 0 |
| Income | Side work | 200 | 150 | -50 |
| Needs | Rent | 1,100 | 1,100 | 0 |
| Needs | Groceries | 380 | 405 | -25 |
| Wants | Eating out | 150 | 184 | -34 |
| Savings | Emergency fund | 300 | 300 | 0 |

A minus sign always means "worse than planned". For income and savings the difference is actual minus plan. For needs and wants it is plan minus actual.

In this sample, 3,150 came in. Needs took 2,025 (64%), wants 260 (8%) and savings 500 (16%), which leaves 365 without a job.

## How to Use

1. Download `sample-2027-budget.csv` and open it. In Google Sheets, use **File > Import**. In Excel, use **Data > From Text/CSV**.
2. Rename the categories and type your own plan for the month.
3. Fill in **Actual** once a week from your bank app.
4. Replace the numbers in **Difference** with the formulas below, so they update by themselves.
5. At the end of the month, move what is left over to savings or debt.

## Formula guide

With the CSV layout above (Group in A, Plan in C, Actual in D):

| Goal | Formula |
|---|---|
| Difference, row 2 | `=IF(OR(A2="Income",A2="Savings"),D2-C2,C2-D2)` |
| Total spent on needs | `=SUMIF(A:A,"Needs",D:D)` |
| Needs as a share of income | `=SUMIF(A:A,"Needs",D:D)/SUMIF(A:A,"Income",D:D)` |

Some Excel versions, such as French ones, use `;` instead of `,` between the parts of a formula.

**Paid every two weeks?** If your first payday is Friday 1 January, 2027 has 27 paydays, and January, July and December get three each. Budget on two and save the third.

## Full 2027 Template Pack

The finished version is on SheetVault 2027: **[Monthly budget spreadsheet 2027](https://sheetvault2027.pages.dev/planners/monthly-budget-spreadsheet-2027)**

It has 24 categories, a transactions sheet with room for 1,500 lines, a month view, a year view with a chart, and a second copy filled with example numbers.

**Before you click:** the full pack costs no money, but the site asks you to finish one partner offer before the download opens, and it may earn a commission. The page also has a smaller free sample that needs no offer.

## License & Disclaimer

The guide and starter file in this repository are free under the [MIT License](LICENSE). The full pack is hosted on SheetVault 2027, is meant for personal use, and is not covered by this license. The sample numbers are made up, and nothing here is financial advice.
