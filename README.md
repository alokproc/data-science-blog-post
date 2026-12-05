# Global Software Developer Compensation in 2024 (CRISP-DM Analysis)

An end-to-end CRISP-DM data science investigation of the **2024 Stack Overflow Annual Developer Survey** (`65,437` respondents, `21,782` valid salary records in `$5,000–$500,000`), examining compensation drivers, AI tool adoption (**Simpson's Paradox**), predictive salary modeling, and realistic career scenarios.

## Project Links

- **Public GitHub Repository:** https://github.com/alokproc/data-science-blog-post
- **Published Blog Post (GitHub Pages):** https://alokproc.github.io/data-science-blog-post/
- **Markdown Blog Post Source:** [blog_post.md](blog_post.md)

---

## Project Motivation

Understanding developer compensation requires looking past surface averages. Globally, developers using AI coding tools report lower median salaries than non-users—yet holding country and experience constant reveals why headline numbers mislead. Using the **CRISP-DM** methodology, this project answers four questions:

1. **What are the most important drivers of developer compensation in 2024, what do they mean, and how strongly do they impact salary?**
2. **Do developers using AI coding tools actually earn less, or does global experience/location skew the headline average (Simpson's Paradox)?**
3. **How accurately can machine learning pipelines predict developer compensation from profile attributes without data leakage or overfitting?**
4. **What does the trained model predict across five concrete "what-if" career transitions (experience, remote enterprise scale, and Germany vs. Canada vs. United States)?**

---

## Libraries & Installation

Tested on **Python 3.11.17** with:

- `pandas==3.1.2`
- `numpy==2.4.6`
- `scikit-learn==1.9.1`
- `matplotlib==3.11.2`
- `seaborn==0.13.2`
- `jupyter==1.1.1` (`nbconvert==7.17.2`, `ipykernel==7.4.0`)

Install dependencies locally and launch the notebook:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook developer_salary_crisp_dm.ipynb
```

Or execute top-to-bottom cleanly from the command line:

```bash
jupyter nbconvert --to notebook --execute --inplace developer_salary_crisp_dm.ipynb
```

---

## Repository File Descriptions

- [`developer_salary_crisp_dm.ipynb`](developer_salary_crisp_dm.ipynb) — Complete CRISP-DM Jupyter notebook (Business Understanding, Data Understanding, leak-free Data Preparation with documented missing/categorical handling, Model Benchmarking, 4 Business Questions + Visuals, Predictive Scenarios, and Conclusion).
- [`data/survey_results_public_2024.csv.gz`](data/survey_results_public_2024.csv.gz) — Official 2024 Stack Overflow Annual Developer Survey responses (`65,437 rows × 114 columns`, gzip-compressed so the full dataset lives directly in the repository; `pandas.read_csv` reads it natively). Uncompressed raw CSV (`152 MB`) can also be downloaded directly from [`StackExchange/Survey`](https://github.com/StackExchange/Survey/raw/refs/heads/main/packages/archive/2024/results.csv).
- [`data/survey_results_schema_2024.csv`](data/survey_results_schema_2024.csv) — Official Stack Overflow survey question schema and data dictionary (`87` mapped questions).
- [`images/`](images/) — High-resolution PNG charts generated directly by executing the notebook (`cover_salary_landscape.png`, `eda_salary_overview.png`, `q1_feature_drivers.png`, `q2_ai_simpsons_paradox.png`, `q3_model_evaluation.png`, `q4_career_scenarios.png`).
- [`docs/index.md`](docs/index.md) & [`blog_post.md`](blog_post.md) — Plain-language stakeholder blog post summarizing the findings (~400 words).
- [`requirements.txt`](requirements.txt) — Pinned Python package versions.
- [`LICENSE`](LICENSE) — MIT license for project code and documentation.

---

## Summary of Results

- **Cleaning & Market Overview:** Filtering `ConvertedCompYearly` to `$5,000–$500,000` removes `1,653` extreme outliers (`$1` to `$16.26M`), yielding **`21,782`** valid records with a global median of **`$69,814`** (`$84,962` filtered mean). Remote workers earn a **`$80,000`** median compared with **`$69,814`** for Hybrid and **`$50,051`** for In-person.
- **Q1 (Primary Drivers):** Test permutation importance shows **country (`Country_grouped`, importance `0.677`)** and **professional coding years (`YearsCodePro_num`, `0.118`)** dominate compensation far ahead of organization size (`0.044`), industry (`0.032`), and developer role (`0.028`).
- **Q2 (AI Adoption Simpson's Paradox):** Globally, AI tool users (`n=13,603`) earn **`$66,000`** median vs. **`$76,307`** for non-adopters (`n=5,356`), largely because global AI adopters have a median of **7 years** pro coding experience vs. **10 years** for non-users. Controlling for country in the **United States (`2,610` AI users vs. `1,401` non-users)** flips the gap: AI users earn **`$145,000`** median (`9` yrs exp) vs. **`$140,000`** (`10` yrs exp).
- **Q3 (Model Evaluation):** All preprocessing fits inside a scikit-learn `Pipeline` after a `75/25` split (`16,336` train / `5,446` test):
  - `DummyRegressor(median)`: Test `R² = -0.0518`, `RMSE = $65,401`, `MAE = $45,359`
  - `Ridge(alpha=10)`: Train `R² = 0.5234`, Test `R² = 0.5215`, `RMSE = $44,112`, `MAE = $29,220`
  - `RandomForestRegressor`: Train `R² = 0.6327`, Test `R² = 0.5316`, `RMSE = $43,643`, `MAE = $28,723`
  - `HistGradientBoostingRegressor`: Train `R² = 0.6540`, Test `R² = 0.5531`, `RMSE = $42,631`, `MAE = $27,583` (~39% MAE reduction over baseline)
- **Q4 (Career Scenarios):** Predicting for a back-end developer with a Bachelor's degree:
  - 3 yrs, Germany, In-person, 20–99 org -> **`$49,341`**
  - 3 yrs, Germany, Remote, 1,000–4,999 org -> **`$59,892`**
  - 10 yrs, Germany, Remote, 1,000–4,999 org -> **`$96,010`**
  - 10 yrs, Canada, Remote, 1,000–4,999 org -> **`$124,001`**
  - 10 yrs, United States, Remote, 1,000–4,999 org -> **`$210,905`**

---

## Acknowledgements & Licensing

- **Dataset:** [2024 Stack Overflow Annual Developer Survey](https://survey.stackoverflow.co/2024) archived on [StackExchange/Survey](https://github.com/StackExchange/Survey), made available under the [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/1-0/).
- **References:** Standard [`scikit-learn`](https://scikit-learn.org/stable/modules/compose.html) ColumnTransformer/Pipeline documentation and Stack Overflow's 2024 Survey overview.
- **Code License:** [MIT License](LICENSE).
