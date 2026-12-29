# Compensation Market Review and Merit Model (Excel)

**The question:** Is a technology team of 60 employees paid fairly against the market, and how should this year's raise budget be spent?

I took the role of a compensation analyst at a fictional Canadian bank. I cleaned salary survey data, priced 8 jobs against the market, measured every employee's pay position, modelled merit raises against a budget and made three recommendations.

All names, salaries and survey figures are made up for this portfolio project. No real employee or survey data is used.

![Dashboard](dashboard.png)

## What I found

- **30% of employees (18 of 60)** are paid more than 10% below market.
- **Data Scientists have the biggest gap**, at 16% below market on average.
- **14 of the 18** employees paid below market work in three jobs: Data Scientist, Data Analyst and Business Analyst.
- **Planned raises cost $193,334**, or 3.3% of payroll, which fits the 3.5% budget of $205,352.
- **A normal merit cycle does not fix everything.** Three top performers stay below 90% of market even after a 6% raise.

## What I recommend

1. **Approve the planned raises.** They fit the budget with $12,019 left over.
2. **Focus on three jobs:** Data Scientist, Data Analyst and Business Analyst.
3. **Make a targeted adjustment for 3 top performers.** Bringing them up to 90% of market takes $19,834. The money left over covers part of it, so about $7,800 more is needed.

## How I did it

| Step | What I did | Excel used |
|---|---|---|
| 1. Clean the survey data | Found and fixed 3 errors: a duplicate row, monthly pay entered as yearly, and swapped P25 and P50 values | Manual review, notes on corrections |
| 2. Match the jobs | Matched 24 survey jobs to 8 internal jobs using duties and level, not titles | COUNTIF to check matches |
| 3. Age the data | Brought surveys from 3 different dates up to March 1, 2027, at 3% a year | Date and growth formula |
| 4. Price each job | Averaged 3 surveys to get one market price per job | AVERAGEIFS, ROUND |
| 5. Measure pay position | Calculated each person's compa-ratio (salary divided by market price) | VLOOKUP, IF |
| 6. Model the raises | Set each raise from performance rating and market position | INDEX and MATCH |
| 7. Present the results | Built a one-page dashboard for leaders | COUNTIF, AVERAGEIFS, charts |

### The merit guide

| Performance rating | Below market (under 0.90) | At market (0.90 to 1.10) | Above market (over 1.10) |
|---|---|---|---|
| Exceeds | 6.0% | 4.5% | 3.0% |
| Meets | 4.0% | 3.0% | 1.5% |
| Developing | 1.5% | 1.0% | 0.0% |

Strong performers paid below market get the largest raises, so the budget rewards performance and helps close pay gaps.

## Limits

- The survey data, the 3% yearly market movement and the 3.5% budget are assumptions. They sit on one tab, so changing them updates the model.
- All three surveys count equally. A real review might give more weight to the survey with the closest job matches.
- The review covers base salary only, not bonuses, benefits or equity.
- It does not test for pay gaps by gender or other groups. That would be a separate pay equity analysis.

## Files

| File | What it is |
|---|---|
| `compensation-market-review.xlsx` | The full workbook: jobs, survey data, employees, assumptions, market pricing and dashboard |
| `dashboard.png` | Picture of the dashboard |

## About this project

I built the workbook in Excel, using Claude as a guide for the method and formulas. Claude also generated the sample data and helped draft this README.

**Swati Sabharwal, CPHR, MHRM**, HR / People Operations professional, Toronto
[LinkedIn: Swati Sabharwal](https://www.linkedin.com/in/swati-sabharwal-m-28aa1a97/) | [GitHub: Swati Sabharwal](https://github.com/swatipeopleops56-pbp)
