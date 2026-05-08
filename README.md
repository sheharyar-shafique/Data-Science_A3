# Data Science - Assignment 03

**Course:** CS4048 Data Science
**Term:** Spring 2026
**Institution:** National University of Computer and Emerging Sciences (NUCES)

## Overview

Statistical analysis of the Medical Cost Personal Dataset (1,338 policyholders, 7 columns) for a health insurance company's actuarial analytics team. The notebook answers all 46 questions across three parts.

## Contents

- `Data Science_A3_21F-9649_21F-9346.ipynb` - main analysis notebook

### Part 1 - Distribution Fitting
- 1.1 Normal distribution fit on BMI (Q1-5)
- 1.2 Binomial distribution on smoker rate (Q6-10)
- 1.3 Poisson distribution on number of dependants (Q11-14)

### Part 2 - Hypothesis Testing
- 2.1 Smokers vs non-smokers charges (Q15-21)
- 2.2 Male vs female charges (Q22-25)
- 2.3 BMI by age group + Pearson correlation (Q26-29)
- 2.4 Regional pricing with Bonferroni correction (Q30-35)

### Part 3 - Investigation
- 3.1 Smoking premium consistency across sexes (Q36-40)
- 3.2 Top BMI quartile non-smoker charges (Q41-46)

## How to Run

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
jupyter notebook "Data Science_A3_21F-9649_21F-9346.ipynb"
```

The dataset is loaded directly from the GitHub URL inside the notebook, so no local data file is required.

## Reproducibility

`np.random.seed(42)` is set at the top of the notebook so the simulation results in section 1.2 are deterministic.
