# Student Performance Analysis
**What actually drives academic success — and does it depend on the subject?**

This project analyzes student performance across Mathematics and Portuguese in two secondary schools in Portugal. Using a three-stage workflow (Google Sheets → SQL → Python), it investigates whether social determinants or institutional support have a greater impact on final grades — and whether that impact differs between a logic-based and a language-based subject.

📓 [Full case study](YOUR_NOTION_LINK_HERE) · 📊 [Tableau dashboard](YOUR_TABLEAU_LINK_HERE)

---

## Key Findings

- **Past failures are the strongest negative predictor** of final grades (r ≈ −0.38). Math failures ripple into Portuguese performance — but not vice versa. Math acts as a system-wide early-warning signal.
- **Motivation outperforms every intervention.** Students who aspire to higher education outperform peers by 4–5 grade points across both subjects — more than any tutoring or support program in the dataset.
- **Institutional support arrives too late.** School support shows a negative grade correlation in both subjects — not because it's harmful, but because it's reactive. Students are already significantly behind by the time they're formally flagged.
- **Variables don't travel equally across subjects.** Study time is nearly 3× more effective in Portuguese than in Math. Workday alcohol consumption hits language learning far harder (r = −0.28) than Math (r = −0.04). Interventions need to be subject-sensitive.

---

## Methodology

| Stage | Tool | Purpose |
|---|---|---|
| Data profiling & cleaning | Google Sheets | Identified delimiters, verified categorical distributions via Pivot Tables |
| Structured querying | SQL | Segmentation and cross-subject merging logic |
| Analysis & visualization | Python (Pandas, Seaborn) | Correlation analysis, composite key merging, heatmaps |

**Dataset:** [UCI Student Performance Dataset](https://www.kaggle.com/datasets/ishandutta/student-performance-data-set) — Cortez & Silva, 2008. Two CSV files (`student-mat.csv`, `student-por.csv`).

Since the dataset has no unique student ID, I constructed a **composite key** from 13 shared demographic attributes to merge both files and isolate a cohort of 382 students enrolled in both subjects.

---

## Repo Structure

```
├── student_performance_analysis.ipynb   # Full analysis notebook
├── README.md
```

> The dataset is not included in this repo. Download it directly from [Kaggle](https://www.kaggle.com/datasets/ishandutta/student-performance-data-set) and place both CSV files in the root folder before running the notebook.

---

## How to Run

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# 2. Install dependencies
pip install pandas seaborn matplotlib

# 3. Add the dataset CSVs to the root folder, then open the notebook
jupyter notebook student_performance_analysis.ipynb
```

---

## About

This project is part of my data analytics portfolio. I'm a Portuguese language teacher with 10+ years of classroom experience transitioning into data analytics — which means the domain knowledge behind the "Teacher's Take" framing isn't decorative. The subject-specific asymmetries in this dataset (why alcohol hits language learning harder, why Math failures ripple outward, why study time efficiency varies by discipline) are findings I could interpret precisely *because* I've spent a decade observing these patterns in real classrooms.

---

*Tools: Python · Pandas · Seaborn · SQL · Google Sheets*
