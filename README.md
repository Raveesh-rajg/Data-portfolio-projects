# Data portfolio — implementation and validation

Twenty portfolio projects, with the executable evidence and remaining integration work visible in one place. The portfolio targets BI engineering, data analysis and business analysis across industries.

[View portfolio](https://raveesh-rajg.github.io/) · [Browse project artifacts](https://raveesh-rajg.github.io/projects.html)

## Current delivery status

| Project | Verified evidence | Delivery status | Remaining boundary |
|---|---|---|---|
| [hospital-price-intelligence](https://github.com/Raveesh-rajg/hospital-price-intelligence) · [CI](https://github.com/Raveesh-rajg/hospital-price-intelligence/actions) | 8 tests · 45/48 mappings | Local pipeline verified | Live MRFs and Evidence dashboard pending |
| [healthcare-claims-pipeline](https://github.com/Raveesh-rajg/healthcare-claims-pipeline) · [CI](https://github.com/Raveesh-rajg/healthcare-claims-pipeline/actions) | 12 tests · exact reconciliation | PySpark CI verified | Delta/Databricks validation pending |
| [ab-testing-framework](https://github.com/Raveesh-rajg/ab-testing-framework) · [CI](https://github.com/Raveesh-rajg/ab-testing-framework/actions) | 38 tests · simulation checks | Local framework verified | Synthetic experiments |
| [causal-inference-casebook](https://github.com/Raveesh-rajg/causal-inference-casebook) · [CI](https://github.com/Raveesh-rajg/causal-inference-casebook/actions) | 9 tests · three methods | Local methods verified | Synthetic causal cases |
| [product-growth-analytics](https://github.com/Raveesh-rajg/product-growth-analytics) · [CI](https://github.com/Raveesh-rajg/product-growth-analytics/actions) | 6 tests · SQL reconciliation | Local analysis verified | Synthetic events; association, not causation |
| [analytics-rag-agent](https://github.com/Raveesh-rajg/analytics-rag-agent) · [CI](https://github.com/Raveesh-rajg/analytics-rag-agent/actions) | 42 tests · guarded SQL | Offline agent verified | Live LLM quality unverified |
| [llm-ops-analytics](https://github.com/Raveesh-rajg/llm-ops-analytics) · [CI](https://github.com/Raveesh-rajg/llm-ops-analytics/actions) | 9 tests · trace and cost checks | Local analytics verified | Synthetic scaled traces; estimated spend |
| [review-nlp-pipeline](https://github.com/Raveesh-rajg/review-nlp-pipeline) · [CI](https://github.com/Raveesh-rajg/review-nlp-pipeline/actions) | 21 tests · resumable ingestion | Local pipeline verified | Live extraction quality unverified |
| [dbt-snowflake-ecommerce](https://github.com/Raveesh-rajg/dbt-snowflake-ecommerce) · [CI](https://github.com/Raveesh-rajg/dbt-snowflake-ecommerce/actions) | 17 models · 73 dbt + 9 Python tests | Local dbt build verified | Live Snowflake validation pending |
| [ga-bigquery-analytics](https://github.com/Raveesh-rajg/ga-bigquery-analytics) · [CI](https://github.com/Raveesh-rajg/ga-bigquery-analytics/actions) | 20 tests · SQL guards and funnel | Local checks verified | BigQuery build and Looker Studio pending |
| [gcp-streaming-pipeline](https://github.com/Raveesh-rajg/gcp-streaming-pipeline) · [CI](https://github.com/Raveesh-rajg/gcp-streaming-pipeline/actions) | 11 tests · retry and buffering | Local streaming logic verified | GCP streaming validation pending |
| [vertex-forecasting](https://github.com/Raveesh-rajg/vertex-forecasting) · [CI](https://github.com/Raveesh-rajg/vertex-forecasting/actions) | 9 tests · backtest and API | Local API verified | Cloud Run deployment pending |
| [insurance-loss-analytics](https://github.com/Raveesh-rajg/insurance-loss-analytics) · [CI](https://github.com/Raveesh-rajg/insurance-loss-analytics/actions) | 12 tests · loss and referral analytics | Local pipeline verified | Synthetic data; native BI report pending |
| [credit-complaint-intelligence](https://github.com/Raveesh-rajg/credit-complaint-intelligence) · [CI](https://github.com/Raveesh-rajg/credit-complaint-intelligence/actions) | 5 tests · planted signal checks | Local analytics verified | Live CFPB ingestion and report pending |
| [marketing-attribution-lab](https://github.com/Raveesh-rajg/marketing-attribution-lab) · [CI](https://github.com/Raveesh-rajg/marketing-attribution-lab/actions) | 5 tests · five models | Local methods verified | Synthetic journeys |
| [powerbi-dax-showcase](https://github.com/Raveesh-rajg/powerbi-dax-showcase) · [CI](https://github.com/Raveesh-rajg/powerbi-dax-showcase/actions) | 4 pages · 5 file/data checks | Power BI project authored | Desktop refresh and advanced interactions pending |
| [tableau-storytelling](https://github.com/Raveesh-rajg/tableau-storytelling) · [CI](https://github.com/Raveesh-rajg/tableau-storytelling/actions) | 4 worksheets · 4 checks | Tableau workbook authored | Native rendering and interactive story pending |
| [looker-lookml-ecommerce](https://github.com/Raveesh-rajg/looker-lookml-ecommerce) · [CI](https://github.com/Raveesh-rajg/looker-lookml-ecommerce/actions) | 15 tests · dbt schema contract | LookML contracts verified | Live Looker validation pending |
| [excel-powerquery-casestudy](https://github.com/Raveesh-rajg/excel-powerquery-casestudy) · [CI](https://github.com/Raveesh-rajg/excel-powerquery-casestudy/actions) | Workbook · 6 cleaning tests | Formula workbook verified | Native Power Query/Power Pivot refresh pending |
| [sql-puzzles](https://github.com/Raveesh-rajg/sql-puzzles) · [CI](https://github.com/Raveesh-rajg/sql-puzzles/actions) | 8 executable SQL exercises | DuckDB execution verified | Vendor portability is documented, not runtime-tested |

## What changed in this audit

- Replaced the review CSV stub with a validated loader and resumable, transactional extraction workflow.
- Corrected LookML customer identity, warehouse column references, delivered-order scope, BRL formatting and nullable-rate denominators.
- Replaced regex-only SQL guards with parsed, scoped table validation and bounded outer limits. Added a DuckDB query timer and disabled external file access.
- Fixed streaming failure acknowledgement and shutdown drain behavior.
- Corrected paid-loss labels, valuation-date censoring and matched-cell development factors.
- Corrected the GA closed-session funnel and added a purchase-only-session regression.
- Added Excel, Power BI and Tableau artifacts with explicit native-validation boundaries.
- Added reproducible run commands, dependency files and GitHub checks.

## What is still unfinished

Native BI work remains: Excel Power Query/Power Pivot integration; Power BI Desktop execution and advanced interactions; Tableau rendering, the full interactive Story and publication; Evidence/Metabase/insurance BI report integrations. Local tests do not complete these steps.

Cloud work remains: live Snowflake and Looker validation, BigQuery dbt execution, Pub/Sub streaming, Cloud Run and optional hosted-model evaluation. The supplied GCP project showed an expired free trial and BigQuery sandbox, with no datasets listed. No billable jobs were run.

## Other repositories

- [clinical-data-warehouse](https://github.com/Raveesh-rajg/clinical-data-warehouse): educational Tkinter/CSV prototype; two isolated authentication checks. It is not production clinical infrastructure.
- [olist-finishing-kit](https://github.com/Raveesh-rajg/olist-finishing-kit): historical planning materials, superseded by the executable dbt repository.

## Evidence policy

Synthetic results are labeled as synthetic. File/schema checks are distinguished from native BI execution. Simulation outcomes are not employer results, causal proof, live-model accuracy or realized financial savings.

