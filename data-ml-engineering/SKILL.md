---
name: data-ml-engineering
description: Reference skill for Apache Airflow, dbt Core, Google BigQuery, PostHog analytics, scikit-learn, pandas, DoWhy, and EconML causal inference. Use when building ETL/ELT pipelines, dbt models, BigQuery queries, product analytics, ML pipelines, or causal/uplift models.
---

# Data Engineering, Analytics & Machine Learning

Reference guide synthesizing patterns from:
- `apache/airflow`
- `dbt-labs/dbt-core`
- `googleapis/python-bigquery`
- `PostHog/posthog`
- `scikit-learn/scikit-learn`
- `py-why/dowhy`
- `py-why/EconML`
- `pandas-dev/pandas`

## 1. Orchestration (`apache/airflow`)
- **Idempotent DAGs**: Parameterize tasks by logical execution date (`{{ ds }}`); use partition-overwrite or `MERGE` so re-runs produce identical outputs.
- **Thin Orchestrator**: Keep heavy compute out of Airflow workers—push transforms to BigQuery, dbt, or Spark; avoid top-level DB/API calls in DAG files (parsed every few seconds).

## 2. Analytics Engineering (`dbt-labs/dbt-core`, `googleapis/python-bigquery`)
- **dbt Layering**: Structure models as `staging` (1:1 source cleanup/renaming) -> `intermediate` (joins/business logic) -> `marts` (wide/dimensional tables). Add `not_null`, `unique`, `accepted_values`, and `relationships` tests.
- **BigQuery Cost & Speed**: Always partition by date/timestamp and cluster by high-cardinality filter keys; avoid `SELECT *` on columnar tables; use `dry_run=True` or `maximum_bytes_billed` in Python clients.

## 3. Product Analytics (`PostHog/posthog`)
- **Event Taxonomy**: Use consistent `object_action` naming (e.g., `checkout_completed`), attach stable `distinct_id` and `identify()`/`alias()` cleanly on login, and avoid high-cardinality PII in event properties.

## 4. Dataframes & Classical ML (`pandas-dev/pandas`, `scikit-learn/scikit-learn`)
- **pandas**: Prefer vectorized operations and `.loc`/`.assign()` over `iterrows()` or chained indexing; specify explicit `dtype`s on ingestion to cut memory.
- **scikit-learn**: Always wrap preprocessing (`SimpleImputer`, `OneHotEncoder`, `StandardScaler`) and estimators inside `Pipeline` + `ColumnTransformer` *after* train/test split to prevent data leakage; evaluate with cross-validation (`StratifiedKFold`/`TimeSeriesSplit`).

## 5. Causal Inference (`py-why/dowhy`, `py-why/EconML`)
- **DoWhy**: Follow the 4-step workflow: **Model** (explicit causal DAG/confounders) -> **Identify** (backdoor/IV/frontdoor) -> **Estimate** -> **Refute** (placebo treatment, random common cause, subset refuters).
- **EconML**: Use Double Machine Learning (`LinearDML`, `CausalForestDML`) or Meta-Learners for heterogeneous treatment effects (CATE) when estimating *who* responds to an intervention, not just average treatment effect (ATE).
