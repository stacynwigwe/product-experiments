<style>
body {background:#faf8f3;color:#263c3b;font:16px/1.7 system-ui,sans-serif;}
.wrapper {max-width:920px;width:auto;margin:auto;}
.wrapper > header,.wrapper > footer {display:none;}
.wrapper > section {float:none;width:auto;max-width:820px;margin:auto;padding:24px 0;}
h1,h2,h3 {font-family:Georgia,serif;color:#183e3c;font-weight:normal;}
h1 {font-size:clamp(2.5rem,7vw,4.2rem);line-height:1.08;margin:18px 0;}
h2 {font-size:1.8rem;margin-top:36px;}
a {color:#245e58;text-decoration:underline;}
.c2-nav {display:flex;gap:20px;flex-wrap:wrap;border-bottom:1px solid #d8dcd5;padding-bottom:16px;}
.c2-label {font-size:12px;letter-spacing:.12em;text-transform:uppercase;color:#526b65;margin-top:32px;}
.c2-intro {font-size:1.2rem;max-width:680px;}
.c2-phases {display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:14px;margin:24px 0;}
.c2-phase {border:1px solid #d8dcd5;padding:20px;background:#fffdf8;}
.c2-phase h3 {font-size:1.5rem;margin:8px 0;}
.c2-phase p {margin:0;}
.c2-action {display:inline-block;background:#183e3c;color:white!important;padding:12px 20px;text-decoration:none;}
img {max-width:100%;height:auto;}
@media(max-width:650px){body{padding:20px;}.c2-phases{grid-template-columns:1fr;}.wrapper > section{padding:0;}}
</style>

<div class="c2-nav"><a href="https://stacynwigwe.github.io/portfolio/">Stacy Nwigwe · Portfolio</a><a href="https://stacynwigwe.github.io/product-experiments/">Product experiments</a></div>

# CLASS SQL Framework

## Overview
A five-step method for translating business questions into SQL queries.


## Purpose
The sequence helps clarify the metric, identify the data, choose filters and calculations, and present the results.


## The Framework (CLASS)

**C: Clarify the Question**  
What exactly are they asking? “Per student? Per grade? Per school? Which timeframe? Which subject?”

**L: Locate the Data**  
Which table(s)/files contain the fields you need? Identify keys, grain, and joins.

**A: Apply the Filters**  
Which rows count? (e.g., Math only, last school year, scores > 70, active students)

**S: Select the Calculation**  
What math answers the question? (COUNT, AVG, SUM, % growth, rank, trend)

**S: Show the Results**  
How should it be presented? (columns, labels, sort, top/bottom N, grouping)


## Quick Checklist (copy/paste before you query)
- **Clarify**: metric, population, timebox, comparison?
- **Locate**: tables, keys, join types, grain?
- **Filter**: includes/excludes, null rules, business rules?
- **Calc**: formula, edge cases, rounding?
- **Show**: column names, sort order, totals, constraints?

 ![CLASS SQL Framework](./images/class_sql_framework.PNG)



## Example (K-12 assessment use case)
**Ask:** “Which elementary schools improved average Math proficiency year-over-year?”  
- **C:** Compare SY2023 vs SY2024, elementary only, proficiency = score ≥ 70.  
- **L:** `students`, `assessments`, `schools`, `school_years`.  
- **A:** subject = 'Math', grades IN (K-5), school_year IN (2023, 2024).  
- **S:** AVG(score≥70) as proficiency_rate; calc change = 2024 − 2023.  
- **S:** Show school_name, 2023_rate, 2024_rate, delta; sort by delta DESC; top 10.


**SQL sketch:**

```sql
WITH base AS (
  SELECT
    s.school_id,
    sy.year,
    AVG(CASE WHEN a.score >= 70 THEN 1.0 ELSE 0.0 END) AS proficiency_rate
  FROM assessments a
  JOIN students st ON st.student_id = a.student_id
  JOIN schools s  ON s.school_id = st.school_id
  JOIN school_years sy ON sy.id = a.school_year_id
  WHERE a.subject = 'Math'
    AND st.grade IN ('K','1','2','3','4','5')
    AND sy.year IN (2023, 2024)
  GROUP BY s.school_id, sy.year
),
pivot AS (
  SELECT
    b2023.school_id,
    b2023.proficiency_rate AS rate_2023,
    b2024.proficiency_rate AS rate_2024,
    (b2024.proficiency_rate - b2023.proficiency_rate) AS delta
  FROM base b2023
  JOIN base b2024
    ON b2023.school_id = b2024.school_id
   AND b2023.year = 2023 AND b2024.year = 2024
)
SELECT sc.school_name, rate_2023, rate_2024, delta
FROM pivot p
JOIN schools sc ON sc.school_id = p.school_id
ORDER BY delta DESC
LIMIT 10;
```
 

