# Retirement Simulation Project
ECON 3015A | Programming for Economics and Analytics
Cal Poly SLO | Fall 2026
## Project Overview
My research question is: How much more money does someone need to save to get through unfavorable market returns, and what happens to a retirement spending plan if the portfolio loses 20% in year 1, 7, or 15? This matters to me because I think about my parents' retirement and my own. Someone can reach a savings goal and still face a bad year right after retiring. I wanted to see what the same spending plan could survive and where it might fall short.
## Data and Methodology
I use annual stock returns, Treasury bond returns, and CPI inflation from 1970 through 2025. Using Python, I test 27 overlapping 30-year retirement periods with a portfolio of 60% stocks and 40% bonds, rebalanced each year. Each simulation starts with $1 million. Money is withdrawn at the beginning of each year, and the remaining balance earns that year's return. Inflation adjusts the following year's planned withdrawal. A period succeeds only if every planned withdrawal can be fully paid for all 30 years.
## My Contribution
The classroom starter supplied the data and the main simulation, backtesting, and withdrawal-rate search structure. My earlier work compared different historical success requirements and calculated the savings needed for the same spending goal. For my final extension, I added a shock_year input and an if statement that replaces one year's portfolio return with a 20% loss. I tested retirement years 1, 7, and 15 separately because I wanted to compare a loss right away, a loss several years into retirement, and a loss around the middle of the 30-year period. The other returns, inflation figures, and spending rule stay the same.
## Results
For $50,000 in first-year spending, moving from an 80% historical success requirement to all tested periods succeeding required about $343,019 more savings, or 40.5% more. I think that is a meaningful cost because it could mean working longer, saving more, or choosing a lower spending goal.

| Historical success requirement | Highest tested withdrawal rate | Required savings |
|---|---:|---:|
| At least 80% | 5.9% | $847,458 |
| 100% | 4.2% | $1,190,476 |

![Historical success by withdrawal rate](withdrawalrates.png)

For the loss tests, I used $1 million and a 4% initial withdrawal, or $40,000. Most retirement periods still succeeded, but replacing one year's return with a 20% loss caused some periods to fail.

| Scenario | Successful periods | Historical success |
|---|---:|---:|
| Historical baseline | 27 of 27 | 100% |
| Loss in year 1 | 23 of 27 | 85.2% |
| Loss in year 7 | 23 of 27 | 85.2% |
| Loss in year 15 | 24 of 27 | 88.9% |

![Successful retirement periods by loss scenario](losstiming.png)

Years 1 and 7 had the same success count, while year 15 had one more successful period. Each test replaces a different historical return, so the comparison does not measure timing alone.
## Conclusions and Limitations
I learned that wanting more protection against bad market returns can mean needing a lot more savings. I also found that a 20% loss does not always make a retirement plan fail, but it can cause some plans to run short.

I think these results are useful, but they cannot predict what will happen to someone retiring today. The historical periods overlap, and the model does not include taxes, fees, Social Security, or pensions. Each loss test also replaces a different historical return, so the results are not just about when the loss happens.

If I continued this project, I would try different loss sizes and retirement lengths to see how much the results change.
## Project Resources
- [My Jupyter Notebook](https://github.com/avanderveen07-wq/3015A-Project/blob/main/Final%20Deliverables.ipynb)
- [Original Safe Withdrawal Rate Project](https://github.com/druce/swr)
- [Historical Return Data](https://pages.stern.nyu.edu/~adamodar/New_Home_Page/datafile/histretSP.html)
- [BLS Inflation Data](https://www.bls.gov/cpi/tables/supplemental-files/historical-cpi-u-202312.pdf)
- [Rhode Island DLT Inflation Data](https://dlt.ri.gov/media/13456/download?language=en)

This project was completed as part of ECON 3015A at California Polytechnic State University.
