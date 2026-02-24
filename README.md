# Night vs. Day Crash Severity Analysis (Miami, FL)
*ThinkStats2 + Python EDA + Hypothesis Testing*

## Overview
This project tests a real-world safety question using U.S. crash records:

**Are crashes more severe at night than during the day?**

I used a large Miami, Florida subset of the US Accidents dataset (2016–2023) and defined “day vs. night” using **astronomical twilight**. The analysis combines exploratory data analysis (EDA) with statistical hypothesis testing to quantify whether severity differs by time-of-day.

---

## Data
- **Dataset:** US Accidents (2016–2023)  
- **Scope:** Miami, FL only (to control for location)  
- **Rows:** 186,760 crash records  
- **Key fields:**
  - `Astronomical_Twilight` (Day/Night)
  - `Severity` (1–4; higher = more severe traffic impact)
  - `Distance(mi)` (road extent impacted)
  - Weather/context variables: temperature, visibility, humidity, precipitation, wind speed

---

## What I did
### 1) Data quality checks + cleaning
- Verified distribution of severity and key numeric variables
- Removed rare, likely-invalid outliers:
  - temperature below 0°F (≈1% of records)
  - humidity below 30% (≈0.31% of records), inconsistent with Miami’s climate norms
- Kept other outliers when cause was unclear (e.g., low visibility could reflect storms)

### 2) EDA (ThinkStats2 style)
- Histograms + descriptive statistics
- PMF/CDF comparisons for Day vs. Night
- Scatter plots / hexbin to check relationships among weather variables

### 3) Hypothesis tests
- **Chi-squared test** on categorical severity distribution (Day vs. Night)
- **One-sided mean-difference test** using `Distance(mi)` as a severity-impact proxy

---

## Key findings
- **Night crashes show higher severity mass** in the upper categories (levels 3–4) relative to day in PMF/CDF comparisons.
- **Hypothesis testing supported the claim** that night crashes are more severe:
  - Chi-squared p-value ≈ 0 (statistically significant association between time-of-day and severity distribution)
  - One-sided mean-difference test p-value ≈ 0 for `Distance(mi)` (night has greater mean distance impact)

Interpretation: after controlling location (Miami), crashes at night tend to be **more severe on average**, consistent with visibility and reaction-time constraints.

---

## Limitations
- “Day vs. night” is simplified to astronomical twilight; it does not include roadway lighting quality.
- The dataset does not include driver behavior variables (speeding, impairment), traffic density, or road type—possible confounders.
- This is an observational analysis; results indicate association, not causation.

---

## Repository contents
- Project paper (summary + interpretation)
- Presentation slides (visuals + findings)
- Notebook / analysis artifacts (Python + ThinkStats2 workflow)

---

## Author
**Chance Xu**  
GitHub: https://github.com/chance-analytics
