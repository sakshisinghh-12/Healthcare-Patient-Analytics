# Healthcare-Patient-Analytics
Healthcare Patient Analytics — OCD Diagnostics (SQL + Excel)


Analysis of 1,500+ patient records to explore demographic and clinical patterns in OCD diagnoses using MySQL and Excel.

# Dataset

Source: OCD Patient Dataset (Kaggle, synthetic clinical data)

Size: 1,500 patients, 17 columns

Fields: age, gender, ethnicity, marital status, education, diagnosis date, obsession type, compulsion type, Y-BOCS severity scores (obsessions & compulsions), comorbidities, medications

# Tools

MySQL · Excel (Pivot Charts, Dashboards)

# Approach

- Wrote SQL queries in MySQL using CTEs and conditional aggregation (CASE WHEN + SUM) to convert raw counts into percentages for gender, ethnicity, and symptom-type breakdowns.

- Exported query results into Excel and built a dashboard with 6 charts: diagnosis trend over time, compulsion/obsession type distribution, ethnicity split, gender split, and marital status × education breakdown.

# Key Findings

- Washing and counting were the most common compulsion types (~21% each).

- Y-BOCS severity scores stayed fairly flat (19–21 out of 40) across all obsession types.

- Gender split was close to even (50.2% male / 49.8% female).

- Ethnicity and compulsion-type distributions were also close to even across categories — likely reflecting the synthetic nature of the dataset rather than a real clinical pattern. Findings here are descriptive, not statistically tested for significance.
