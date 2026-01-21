# Insights into Student Well‑Being (PSY100 Survey)

This repository contains a small data analysis project exploring **happiness and self‑esteem trends in PSY100 students**, summarized as both:

- **A one‑page infographic**: `final_infographic.png`
- **A full analysis report (with R code + outputs)**: `final_analysis_report.pdf`

## Statistical principles demonstrated (for employers)

- **Data cleaning & basic preprocessing**: handling missing values (NA removal)
- **Descriptive statistics**: mean, median, quartiles, standard deviation
- **Distributions**: frequency distributions (categorical) and histograms (quantitative)
- **Conditional distributions**: comparing distributions across groups (e.g., by gender)
- **Contingency tables & proportions**: cross‑tabulations with row percentages
- **Relationship/association analysis**: Pearson correlation between two quantitative variables
- **Sampling distributions & simulation**: resampling to study sample means and the **standard error**
- **Statistical communication**: translating tables/plots into narrative conclusions

## Infographic (quick view)

![Insights into Student Well‑Being infographic](final_infographic.png)

## Full report

- `final_analysis_report.pdf` (download/view in GitHub)

## Project overview

Using a survey dataset of **\(n = 657\)** PSY100 students, the analysis examines:

- **Distributions** of gender, term course load, happiness scores, and self‑esteem (Rosenberg) scores
- **Conditional distributions** (course load by gender; happiness by gender; self‑esteem by gender)
- **Association** between happiness and self‑esteem
- **Sampling distributions of sample means** (via simulation/resampling)

## Data + measures

The dataset is stored as `data/PSY100.csv` and includes:

- **`Gender`**: categorical (Female/Male in this dataset)
- **`Term_Courseload`**: number of courses taken in the term (coded as integers; observed values \(1\)–\(5\) here)
- **`Happiness_Score`**:
  - 5 items, each on a 7‑point Likert scale (1 = strongly disagree … 7 = strongly agree)
  - total score range: **5–35**
- **`Rosenberg_Score`** (Rosenberg Self‑Esteem Scale):
  - score range: **0–30**
  - **15–25**: within “normal” range (per the report)
  - **< 15**: suggests low self‑esteem

## Headline results (from the report)

All values below come from `final_analysis_report.pdf` (rounded for readability):

- **Gender distribution**:
  - Female: **472 (71.8%)**
  - Male: **185 (28.2%)**
- **Term course load distribution**:
  - 1 course: **27 (4.1%)**
  - 2 courses: **175 (26.6%)**
  - 3 courses: **421 (64.1%)**
  - 4 courses: **32 (4.9%)**
  - 5 courses: **2 (0.3%)**
- **Overall score summaries**:
  - Happiness: mean **21.5** (SD **6.0**) on a 5–35 scale
  - Rosenberg self‑esteem: mean **17.2** (SD **5.3**) on a 0–30 scale
- **By gender (means)**:
  - Happiness: Female **21.4**, Male **21.9** (very similar)
  - Rosenberg self‑esteem: Female **16.7**, Male **18.7** (men higher on average)
- **Happiness ↔ self‑esteem association**:
  - Pearson correlation \(r\) = **0.556**

## Methods (what was done)

The report shows an R‑based workflow, including:

- **Cleaning**: dropping missing values
- **Visualization**: bar plots, histograms, and side‑by‑side boxplots
- **Tables**: frequency tables + contingency tables (with row percentages)
- **Association**: correlation between `Happiness_Score` and `Rosenberg_Score`
- **Simulation** (sampling distributions of sample means):
  - repeated sampling of means for multiple sample sizes \(n = 2, 5, 15, 30, 100, 300\)
  - reported that larger \(n\) yields smaller standard error (e.g., smallest at \(n = 300\))

R packages referenced in the report include `tidyverse`, `ggplot2`, `mosaic`, `janitor`, and `RColorBrewer` (among others).

## Repository contents

```text
data/
  PSY100.csv
final_infographic.png
final_analysis_report.pdf
README.md
```

## Credits

- **Team members** (per the report): Edward Lee, Danny Han, Luke Peters
- **Artwork credit** (per the report): Allison Horst
