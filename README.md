# 🔬 Global Cancer Patients Analysis (2015–2024)

A data analysis project exploring key risk factors, economic burden, and predictors of cancer severity and survival using a dataset of 50,000 global cancer patient records spanning a decade.

---

## 📁 Dataset Overview

| Attribute | Details |
|-----------|---------|
| **File** | `global_cancer_patients_2015_2024.csv` |
| **Records** | 50,000 patients |
| **Time Period** | 2015 – 2024 |
| **Countries** | USA, UK, India, China, Brazil, Germany, Canada, Australia, Russia, Pakistan |
| **Cancer Types** | Lung, Leukemia, Breast, Colon, Skin, Cervical, Prostate, Liver |
| **Cancer Stages** | Stage 0, I, II, III, IV |

### Columns

| Column | Type | Description |
|--------|------|-------------|
| `Patient_ID` | String | Unique patient identifier |
| `Age` | Integer | Patient age (20–89 years) |
| `Gender` | String | Male / Female / Other |
| `Country_Region` | String | Country of diagnosis |
| `Year` | Integer | Year of diagnosis |
| `Genetic_Risk` | Float | Genetic predisposition score |
| `Air_Pollution` | Float | Exposure level score |
| `Alcohol_Use` | Float | Alcohol consumption score |
| `Smoking` | Float | Smoking intensity score |
| `Obesity_Level` | Float | Obesity score |
| `Cancer_Type` | String | Type of cancer diagnosed |
| `Cancer_Stage` | String | Stage at diagnosis |
| `Treatment_Cost_USD` | Float | Total treatment cost in USD |
| `Survival_Years` | Float | Years survived post-diagnosis (0–10) |
| `Target_Severity_Score` | Float | Overall cancer severity score |

---

## 🛠️ Libraries Used

```python
import numpy as np
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
from scipy.stats import linregress
```

---

## 📊 Analysis Sections & Methods

### 1. Descriptive Analysis

**Objective:** Understand the distribution of core demographic and clinical variables.

**Methods:**
- **KDE Plot + Histogram** : Used to visualize the age distribution of patients. KDE reveals the probability density, while the histogram shows raw frequency across 30 bins.
- **Bar Plot with Annotations** : Used for gender distribution; counts for each gender are overlaid directly on bars for readability.
- **Pie Chart** : Used to display the country/region distribution, making proportional comparisons intuitive across 10 countries.
- **Bar Plot** : Used for cancer type and cancer stage distributions to compare case volumes across categories.
- **KDE Plot + Histogram** : Applied again to `Treatment_Cost_USD` to assess whether cost is normally distributed or skewed.

**Key Statistics (from `.describe()`):**

| Metric | Age | Treatment Cost (USD) | Survival Years |
|--------|-----|----------------------|----------------|
| Mean | 54.4 | $52,467 | 5.0 |
| Std Dev | 20.2 | $27,363 | 2.9 |
| Min | 20 | $5,000 | 0.0 |
| Max | 89 | $99,999 | 10.0 |

---

### 2. Risk Factor Analysis

**Objective:** Measure the statistical relationship between each risk factor and cancer severity.

**Risk Factors Analyzed:** Genetic Risk, Air Pollution, Alcohol Use, Smoking, Obesity Level

**Method:** Simple Linear Regression using `scipy.stats.linregress`

For each risk factor:
- Fitted a regression line against `Target_Severity_Score`
- Extracted **slope**, **intercept**, **R²** (coefficient of determination)
- Plotted the trend line alongside a line plot using `sns.lineplot`

This method quantifies how strongly each risk factor predicts severity a higher R² value indicates a stronger linear relationship.

---

### 3. Early-Stage Diagnosis Rate by Cancer Type

**Objective:** Determine what proportion of patients are diagnosed at Stage 0 or Stage I for each cancer type.

**Method:**
- Filtered patients by cancer type using boolean indexing
- Computed `value_counts()` on `Cancer_Stage` per cancer type
- Summed Stage 0 and Stage I counts and divided by the total for that cancer type
- Expressed as a percentage

**Key Insight:**

Across all 8 cancer types, early-stage (Stage 0 + Stage I) detection rates fall within a narrow band of **38% to 41%**, meaning roughly **6 in 10 patients** are diagnosed at advanced stages (Stage II, III, or IV).

| Cancer Type | Early-Stage Detection Rate |
|-------------|---------------------------|
| Liver | 40.61% (highest) |
| Skin | 40% |
| Cervical | 39–40% |
| Breast | 39% |
| Prostate | 39% |
| Colon | 39% |
| Leukemia | 38–39% |
| Lung | 38.43% (lowest) |

**Inference:** The near-uniform rates across types suggest systemic gaps in early detection rather than cancer-specific screening failures. Lung cancer's lower rate aligns with its characteristically late symptom onset. Improving screening infrastructure and public awareness could push early detection above 50% which directly improves survival outcomes.

---

### 4. Predictors of Cancer Severity & Survival Years

**Objective:** Identify which features most strongly correlate with `Target_Severity_Score` and `Survival_Years`.

**Features Examined:** Age, Genetic Risk, Air Pollution, Alcohol Use, Smoking, Obesity Level

**Methods:**
- **Pearson Correlation** :Measures linear correlation and is sensitive to the magnitude of values.
- **Spearman Correlation** :Measures rank-order (monotonic) correlation which is robust to outliers and non-linear relationships.

Both methods were applied and their results concatenated into a unified correlation table using `pd.concat` for side-by-side comparison. This dual approach ensures findings are not an artifact of linearity assumptions.

---

## 💡 Key Insights

1. **Age is broadly distributed** (mean 54 years), indicating cancer affects all adult age groups, with no extreme skew toward elderly patients alone.

2. **Gender distribution is near-equal** :Male (33.6%), Female (33.4%), Other (33.0%) this is suggesting that the dataset is well-balanced across gender groups.

3. **Treatment costs are uniformly distributed** from $5,000 to $100,000, with a mean of $52,467, reflecting wide variability in treatment approaches and healthcare systems across countries.

4. **Survival years are evenly spread** (0-10 years, mean 5), indicating the dataset captures both short-term and long-term patient outcomes.

5. **Risk factors show positive correlation with severity** shows each of the five risk factors (genetic risk, air pollution, alcohol use, smoking, obesity) demonstrates a positive slope in linear regression, meaning higher exposure levels are associated with higher severity scores.

6. **Early-stage detection is consistently low (38-41%)** across all cancer types and the most actionable finding in the dataset. Systemic improvements to early screening could have the highest impact on survival outcomes.

7. **Country distribution is relatively even** across 10 countries, making this a globally representative dataset.

---

## 📂 Project Structure

```
├── global_cancer_patients_2015_2024.csv   # Raw dataset
├── CancerDataAnalysis.ipynb               # Main analysis notebook
└── README.md                              # Project documentation
```

---

## 🚀 How to Run

1. Clone the repository or download the files.
2. Install dependencies:
   ```bash
   pip install numpy pandas seaborn matplotlib scipy
   ```
3. Launch Jupyter and open the notebook:
   ```bash
   jupyter notebook CancerDataAnalysis.ipynb
   ```
4. Run all cells from top to bottom.

---

## 👤 Author

Developed as a data analysis project to explore cancer patient outcomes using statistical and visual methods across global patient data (2015–2024).
