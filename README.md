# Healthcare Operations Performance Analysis

**Where is a multi-specialty clinic losing time, capacity and money, and what should managers look at first?**

An Excel dashboard and management report covering patient demand, staffing, wait times and cost across four departments.

> **This project uses simulated practice data.** It does not describe a real clinic, its patients or its providers.

## Key findings

| Visits | Operating cost | Staff utilization | Average wait | Cost per visit | Completion rate |
|---|---|---|---|---|---|
| 910 | $142,000 | 93.3% | 30.0 min | $156 | 94.2% |

- **Orthopedics has the longest wait (41.7 minutes) despite the lowest staff utilization (89.0%).** This points to scheduling and patient flow, not only staffing.
- **Pediatrics is close to full capacity.** It handles the most visits (293) at 97.7% utilization.
- **Cardiology costs the most per visit ($245)**, more than twice the Pediatrics cost ($105).

![Average wait by department](images/wait_time_by_department.png)

![Cost per visit by department](images/cost_per_visit_by_department.png)

## What I would recommend to a clinic

1. Review Orthopedics appointment templates and patient flow before adding staff.
2. Monitor capacity in Pediatrics and Cardiology, where utilization is 95% or higher.
3. Compare Cardiology's service mix and cost drivers before setting cost targets.

## Tools and skills

**Excel** (dashboard, charts, KPI calculations, data checks) · **Word** (management report) · capacity and utilization analysis · cost analysis · scenario planning · executive reporting

## What's in this repository

| File | Contents |
|---|---|
| `Healthcare_Operations_Analysis.xlsx` | Dashboard, department and provider summaries, data, and quality checks with definitions |
| `Healthcare_Operations_Management_Report.docx` | Report written for clinic managers |
| `data/clinic_activity_simulated.csv` | The 24 activity records, viewable on GitHub |
| `images/` | Charts shown above |

To explore it, open the Excel file and select **Download**. Start with the Dashboard sheet, then see "QA & Definitions" for how each measure is calculated.

## Limitations

- The data is a small simulated sample: 24 records dated January 2-29, 2026.
- Average wait is weighted by visits. The unweighted average is 31.4 minutes.
- The results are descriptive. They don't explain causes or support a forecast.

---

**Asma Jahan**, Health Data & Business Analyst · [LinkedIn](https://www.linkedin.com/in/asma-jahan-unc/) · [Tableau](https://public.tableau.com/app/profile/asma.jahan/vizzes) · asma.jm646@gmail.com
