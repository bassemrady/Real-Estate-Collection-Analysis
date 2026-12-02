# Real Estate Collection Analysis

A Power BI graduation project by **Bassem Walid Rady**. The report tracks unit sales and installment collection across eight developments, with views for overall performance, cash, bank payments, and bank-by-bank comparison.

![Real estate portfolio dashboard](screenshots/real-1.webp)

## View the report

- [Download the 33-page PDF preview](Real-Estate-Collection-Analysis.pdf)
- [Browse all 33 dashboard screenshots](screenshots)
- [Open the online portfolio gallery](https://bassemrady.github.io/#projects)

The screenshots and PDF show the published portfolio preview. The downloadable Power BI project uses synthetic data, so its totals differ from the preview.

## Open in Power BI Desktop

1. Download this repository using **Code > Download ZIP**, then extract the entire ZIP into one folder.
2. Open **Real_Estate1.pbip** in a current version of Power BI Desktop. Keep both the **Real_Estate1.Report** and **Real_Estate1.SemanticModel** folders beside it.
3. On first open, select **Home > Refresh** to populate the model from the sample data embedded in Power Query. No external workbook or database connection is required.
4. Open a development from the main portfolio page and navigate between **Overall**, **Cash**, **Bank**, and **Bank-wise**.

## What the report covers

| View | What to look for |
| --- | --- |
| Overall | Unit sales, issued and collected installment amounts, outstanding balances, and collection rates |
| Cash | The same collection measures for cash purchases, with installment-level detail |
| Bank | Collections and outstanding installments for bank-financed purchases |
| Bank-wise | Comparison of collection amounts and rates across banks |

Power Query reshapes seven installment columns into rows and appends the development queries for portfolio-level analysis. DAX measures drive the KPIs and comparisons. My assigned development scope covered **Degla Palms 6 October** and **Lake Front 6**, with four report views for each development.

The public model includes 192 synthetic unit records across eight developments. Fictitious client and contract identifiers are provided to preserve the model schema. The original workbook and local model cache are excluded.
