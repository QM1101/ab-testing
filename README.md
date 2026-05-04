# A/B Testing — E-Commerce Conversion & Mobile Game Retention

Two end-to-end A/B testing analyses covering hypothesis testing, bootstrap simulation, and statistical inference in Python.

---

## Project 1: E-Commerce Web Page Conversion Rate

**File:** `AB Test Easy Project.ipynb` | **Data:** `sample ab_data.csv`

An e-commerce company ran an A/B test to decide whether to launch a new webpage. The goal is to determine whether the new page (treatment) produces a statistically significantly higher conversion rate than the old page (control).

### Key Steps
- Cleaned misaligned group/page assignments and removed duplicate user entries
- Calculated conversion rates: control vs treatment
- Implemented z-test from scratch using the pooled proportion formula
- Verified results using `statsmodels.stats.proportions_ztest`
- Visualized conversion rate over time by group

### Result
The new page produced a statistically significantly higher conversion rate than the old page (p < 0.05). **Recommendation: launch the new page.**

---

## Project 2: Cookie Cats Mobile Game — Player Retention A/B Test

**File:** `AB Test Hard Project.ipynb` | **Data:** `cookie_cats.csv`

Cookie Cats is a popular mobile puzzle game. The game features "gates" that require players to wait or make a purchase before continuing. This analysis tests whether moving the first gate from **level 30** (control) to **level 40** (treatment) affects player retention in 90,189 players.

### Key Steps
- Removed extreme outlier (player with 49,854 game rounds in one week)
- Explored player behavior with boxplots, density plots, and correlation heatmaps
- Compared 1-day and 7-day retention rates between gate_30 and gate_40
- **Bootstrap simulation** (1,000 iterations): estimated probability that gate_30 outperforms gate_40
- Implemented z-test and t-test both from scratch and using `statsmodels`

### Results

| Metric | Gate 30 (Control) | Gate 40 (Treatment) |
|---|---|---|
| 1-day retention | 44.8% | 44.2% |
| 7-day retention | 19.0% | 18.2% |

- Bootstrap: **96%** probability that 1-day retention is higher at gate 30
- Bootstrap: **99.8%** probability that 7-day retention is higher at gate 30
- Both z-test and t-test confirm the difference in 7-day retention is statistically significant

**Recommendation: keep the gate at level 30.** Moving it to level 40 significantly reduces long-term player retention.

---

## Tech Stack

**Language:** Python

**Key libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`, `statsmodels`

**Methods:** A/B testing, z-test (from scratch + statsmodels), t-test, bootstrap simulation, proportion hypothesis testing
