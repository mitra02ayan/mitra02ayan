# Hi, I'm Ayan Mitra

Data Analyst at **Sun King** (pay-as-you-go solar, Africa and Asia). I build the data that field teams and product teams make decisions with: SQL pipelines, Looker models and dashboards, and Airflow jobs.

I'm interested in **product analytics, experimentation, data science, product management and data engineering**.

### Featured projects

**[payg-experimentation-platform](https://github.com/mitra02ayan/payg-experimentation-platform)**: A/B testing platform for a customer app
- Simulated experiments with known true effects; the analysis recovers them (8/8 confidence intervals cover the truth)
- CUPED, the delta method, sample-ratio checks, A/A tests, sequential testing and power planning
- Automated ship / iterate / invalid readouts, plus a Streamlit dashboard
- Stack: Python, dbt, DuckDB, SciPy, Streamlit, CI

**[payg-flexible-topups](https://github.com/mitra02ayan/payg-flexible-topups)**: PM case study, from an "iterate" A/B result to a launch plan
- Discovery: 21% of customers had 73% of dark days, and 54% of the extra top-ups came while the light was still on
- Sized 4 options in the simulator; recommended a rescue top-up that keeps 72% of the benefit and cuts the extra fees by 42%
- PRD, experiment plan (power 78% to 84% by measuring customers who go dark), phased launch plan and an 11-slide deck
- Stack: Python, DuckDB, SciPy, reportlab, CI (every number in the docs is checked by tests)

**[payg-demand-forecasting](https://github.com/mitra02ayan/payg-demand-forecasting)**: shop demand forecasting when stockouts hide demand
- 1,200 shop × product series; stockouts hid 11% of demand, so models trained on sales forecast low
- Global gradient boosting with stockouts treated as censored (EM), and calibrated negative binomial intervals (79.9% inside the 80% interval)
- Forecast-based reorder levels cut lost sales from 11.4% to 8.5% at the same stock
- Stack: Python, scikit-learn, SciPy, Streamlit, CI

**[payg-risk-platform](https://github.com/mitra02ayan/payg-risk-platform)**: credit risk and collections targeting
- Point-in-time model that predicts which accounts will fall 30+ days behind (LightGBM)
- Uplift model that picks which late accounts to call
- Stack: Python, dbt, DuckDB, Dagster, CI

All four projects use only synthetic data.

### Tools
SQL (Redshift, DuckDB) · Python (pandas, SciPy, scikit-learn) · dbt · Looker / LookML · Airflow · Dagster · Streamlit · AWS S3 · Git · GitHub Actions

### Contact
Email: ayanmitra102@gmail.com · LinkedIn: [www.linkedin.com/in/ayan-m-42183522b](https://www.linkedin.com/in/ayan-m-42183522b)
