# Manufacturing quality and production

[Open the interactive Tableau dashboard](https://public.tableau.com/app/profile/shweta.biradar5755/viz/Manufacturingprojectkpi_Tableau/QualityandPerformanceDashboard)

**Business question** — Which departments and operations should a quality team investigate first?

A department with the most rejected units may also produce the most units. I compared rejection counts with production volume to help distinguish the size of a problem from how frequently it occurs.

## Analysis workflow

1. Used SQL to organize production records and check data quality.
2. Compared manufactured and rejected quantities by department, machine and operation.
3. Built dashboard views in Excel, Power BI and Tableau to review production, rejection and delivery performance.

## How to read the dashboard

| Question | What to check |
| --- | --- |
| Where is the largest volume of waste? | Rank operations by rejected quantity. |
| Which department has a higher share of rejected units? | Divide rejected units by total units produced for the same period and department. |
| Is a pattern persistent? | Compare the same department across quarters and inspect machine-level results. |

## Why the denominator matters

Illustrative example using sample numbers, separate from the dashboard data.

| Department | Produced | Rejected | Rejection rate |
| --- | ---: | ---: | ---: |
| A | 10,000 | 200 | 2% |
| B | 2,000 | 100 | 5% |

Department A has more rejected units. Department B has the higher rejection rate. For a process review, I would start with B and check whether the difference persists for similar products and machines.

[Back to my portfolio](https://github.com/biradarr174-design)
