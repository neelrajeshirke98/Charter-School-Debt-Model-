# Charter School Revenue Bond Model

An Excel model that tests whether a charter school can afford a $26.5M bond issue under different enrollment outcomes.

> **Hypothetical case.** Northfield Preparatory Academy is a fictional K-8 school. All figures are illustrative assumptions, not real financial data.

## The question it answers

If enrollment grows more slowly, or students leave faster than hoped, can the school still pay its bonds and meet its lender covenants?

## Transaction snapshot

| Item | Value |
|---|---|
| Bond | Series 2027A tax-exempt revenue bonds |
| Par amount | $26.5M |
| Interest rate (assumed) | 5.75% fixed |
| Final maturity | FY2057 (30 years) |
| Maximum annual debt service | ~$1.93M |
| New facility capacity | 850 students (up from 560) |
| Covenants | Minimum DSCR 1.10x, minimum 45 days cash on hand |

## Scenario results (FY2029-FY2036)

| | Base | Downside | Severe |
|---|---|---|---|
| Student retention | 88% | 86% | 82% |
| New students per year | 165 | 150 | 125 |
| Per-pupil funding growth | 2.5% | 2.0% | 1.5% |
| Minimum DSCR | 1.31x | 1.06x | 0.57x |
| Years below covenant | 0 | 1 | 8 |
| Covenant result | Pass | Breach (1 year) | Breach (8 years) |

**Takeaway:** the deal works if enrollment hits plan. It is tight if growth slows, and it fails if retention falls. The first years after the new building opens carry the most risk.

## Workbook structure

| Sheet | What it does |
|---|---|
| **Notes** | Purpose, method, key terms and limitations (read first) |
| **Summary** | Side-by-side scenario results, sources & uses, and charts |
| **Assumptions** | All inputs: school profile, bond terms, enrollment scenarios, revenue and cost drivers |
| **Debt Service** | Sources & uses and a 30-year debt service schedule |
| **Base / Downside / Severe Case** | Enrollment, revenue, expenses, net operating income and DSCR for each scenario |

## Key terms

- **DSCR (debt service coverage ratio):** income available to pay debt divided by that year's debt payment. Above 1.0x means the school can cover it.
- **Covenant:** a promise to lenders, such as keeping DSCR above 1.10x.
- **MADS:** the largest single year of debt service.
- **Capitalized interest:** bond money set aside to pay interest while the building is under construction.

## How to use

1. Download `Charter_School_Bond_Model.xlsx` and open it in Excel.
2. Change the blue input cells on the **Assumptions** sheet.
3. The scenario sheets and Summary update automatically.

## Limitations

Annual periods only (real bonds pay semi-annually). No bond insurance. Illustrative only, not a credit rating or investment advice.

## Tools

Microsoft Excel (linked sheets, scenario analysis, charts)

## Author

**Neel Rajeshirke**
M.S. Finance, UT Dallas
[linkedin.com/in/neelrajeshirke](https://linkedin.com/in/neelrajeshirke)
