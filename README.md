# Employee Attrition Analysis

Why staff leave a 1,450-person distribution company, who is most at risk, and how many leavers to plan for next year.

![Attrition by department](outputs/chart_department.png)

## The question
The HR Director of Volta Distribution Ltd (a fictional company in Ghana) was concerned that staff turnover was rising. She asked four questions:
1. How many people leave each year, and where?
2. What makes people more likely to leave?
3. Which current staff are most at risk?
4. How many leavers should the company expect next year, and what will it cost?

## Key findings
- **Annual attrition is 19.3%** (230 leavers). Customer Service loses 23.5% of its staff a year and Logistics 17.2%, against 8 to 9% in Finance, HR and IT.
- **Overtime is the strongest driver.** Staff on regular overtime have about three times the odds of leaving (odds ratio 3.3, 95% CI 2.4 to 4.6).
- **41% of new starters leave within their first year.**
- **Pay below peers and long waits for promotion matter.** Staff paid 10% more than their peers have about 15% lower odds of leaving. Staff who have waited four or more years for promotion have 70% higher odds.
- **About 246 leavers are expected in the next 12 months** (likely range 198 to 294), peaking in January. The estimated replacement cost is **GHS 3.3 million**.

- ## Power BI dashboard
![Power BI dashboard: attrition overview](outputs/dashboard_overview.png)

The dashboard can be filtered by department, job level and gender. Download it from `dashboard/attrition_dashboard.pbix` and open it in Power BI Desktop.

*Note: the dashboard shows leavers as a share of everyone employed during the year (15.9%). The headline figure of 19.3% divides by average headcount, the standard HR measure. Rates by department, overtime and other groups are the same in both.*

![Overtime and attrition](outputs/chart_overtime.png)

## Recommendations
| # | Action | Owner | Measure of success |
|---|--------|-------|--------------------|
| 1 | Review rotas and staffing in Customer Service and Logistics to reduce regular overtime | Operations heads with HR | Staff on regular overtime down by a third by June 2027 |
| 2 | Give every new starter a buddy and check-ins at 30, 60 and 90 days | HR | First-year attrition below 30% |
| 3 | In the 2027 salary review, prioritise staff paid well below peers at the same level | HR and Finance | Fewer staff below 90% of peer median pay |
| 4 | Review everyone in the same grade for 4+ years and publish promotion criteria | HR with department heads | Fewer staff waiting 4+ years |
| 5 | Use risk bands to plan stay conversations in high-risk departments | HR business partners | Lower attrition among High-risk staff |
| 6 | Plan recruitment for about 250 leavers, hiring ahead of the January peak | Recruitment | Monthly leavers tracked against forecast |

Cutting attrition by a fifth would save about **GHS 665,000 a year**.

![Forecast of leavers](outputs/chart_forecast.png)

## Method
1. **Data audit and cleaning.** Found and fixed seven types of data problem (see the log below).
2. **Descriptive analysis.** Attrition rates by department, overtime, length of service, pay, promotion and satisfaction.
3. **Chi-square tests** to check which differences are statistically significant.
4. **Logistic regression** to measure each factor's effect with the others held constant. Results are reported as odds ratios.
5. **Model testing** on 25% of staff held back from training (AUC 0.68).
6. **Risk scoring** of current staff into High, Medium and Low bands, reported by department.
7. **Holt-Winters forecast** of monthly leavers, tested on the last six months against a "same month last year" benchmark.
8. **Cost estimate**, assuming replacing a leaver costs about three months' pay.

## Data quality log
| # | Problem | Rows | Fix |
|---|---------|------|-----|
| 1 | Exact duplicate rows | 12 | Removed |
| 2 | Department names spelt different ways | about 75 | Mapped to 7 standard names |
| 3 | Pay stored as text (e.g. "GHS 4,520") | about 75 | Converted to numbers |
| 4 | Overtime coded Y/N | 40 | Changed to Yes/No |
| 5 | Two date formats in hire_date | about 70 | Both formats read correctly |
| 6 | Impossible ages (3, 199, 220) | 3 | Replaced with median age for the job level |
| 7 | Missing satisfaction, distance and training values | 44, 30, 23 | Filled with the department median |
| 8 | Hire date later than exit date | 6 | Excluded from length-of-service analysis |

## Responsible use
- Risk scores are reported by department only and should guide supportive action, not decisions about individuals.
- Gender was excluded from the model. Men and women are equally represented in the High-risk band (15% each).

## Limitations
- Satisfaction and manager ratings are self-reported.
- The analysis shows links, not proof of cause.
- The risk model is a guide to where to look and cannot predict any one person's decision.
- The forecast assumes conditions stay much as they are.

## Repository contents
| Folder | Contents |
|--------|----------|
| `notebooks/` | `attrition_analysis.ipynb`: the full analysis, step by step |
| `data/` | Raw data (`employees.csv`, `monthly_headcount.csv`) and the cleaned file |
| `outputs/` | Charts, odds ratios, risk counts by department and the 12-month forecast |
| `dashboard/` | Power BI file (`attrition_dashboard.pbix`) |

## Tools
Python (pandas, NumPy, SciPy, statsmodels, scikit-learn, matplotlib), Google Colab, Power BI

## Data note
The data describe a fictional company and were generated for practice. No real employee information is used.

## Author
Samuel Aseye Amedofu, Business and Data Analyst
[LinkedIn](https://www.linkedin.com/in/samuel-amedofu) | aseye.amedofu@gmail.com
