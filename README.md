<p align="center">
  <img src="hero.svg" alt="Chrish Pep Felix A — Data Scientist and AI / ML Engineer" width="100%"/>
</p>

<p align="center">
  <a href="https://chrisha-tech.github.io"><img src="https://img.shields.io/badge/Portfolio-chrisha--tech.github.io-5ec4f7?style=flat-square&labelColor=0b0b0f" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/chrish-pep-felix"><img src="https://img.shields.io/badge/LinkedIn-chrish--pep--felix-5ec4f7?style=flat-square&labelColor=0b0b0f&logo=linkedin" alt="LinkedIn"/></a>
  <a href="mailto:chrishpepfelixa@gmail.com"><img src="https://img.shields.io/badge/Email-chrishpepfelixa%40gmail.com-5ec4f7?style=flat-square&labelColor=0b0b0f&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

Data Scientist specialising in credit risk, customer lifetime value, causal inference and calibration. MSc Data
Science & AI at the University of Liverpool (dissertation submitted); before that, ML extraction at Filed
(F1 0.94 on 200+ tax files a day) and Python data pipelines at DHL (250+ hours of manual work saved a month).
I test every model on data it hasn't seen, and I publish the results that go against me too: ablations, leakage
I found, baselines that won.

<p align="center"><img src="metrics.svg" alt="Headline results" width="100%"/></p>

### Credit, CLV and causal inference

| Project | What to look at |
| --- | --- |
| **[Lending Strategy Lab](https://github.com/ChrishA-tech/lending-strategy-lab)** | Credit-risk backtest on 179,235 real Bondora loans: vintage default forecasts, loan NPV, payment-capped approval and break-even pricing. Calibration reported honestly, including where the model overpredicts defaults and is not yet suitable for setting real loan prices. |
| **[Customer Retention & Lifetime Value](https://github.com/ChrishA-tech/customer-retention-clv)** | BG/NBD lifetime value and out-of-time churn modelling. Ranking by churn risk x predicted spend captures 43.5% of churn-lost revenue in the top 500 contacts, vs 10.2% under random selection. Brier score, calibration error and drift reported; retention trial sized at 1,363 customers per arm. Tests and CI. |
| **[Email Uplift Targeting](https://github.com/ChrishA-tech/email-uplift-targeting)** | Causal uplift on a real 64,000-customer randomised test: S-, T- and X-learners benchmarked on held-out Qini, inverse-propensity policy evaluation, and the honest result that no targeting policy significantly beats mailing everyone. Tests and CI. |
| **[Credit Risk in R](https://github.com/ChrishA-tech/r-credit-risk)** | Logistic, glmnet and GAM models with a cost-sensitive decision threshold: 21% lower expected error costs with a training-chosen threshold under a 5:1 cost matrix. Tests and CI. |
| **[TensorFlow Credit Validation](https://github.com/ChrishA-tech/tensorflow-credit-validation)** | Challenger validation done properly: TensorFlow vs logistic regression, calibration bins, bootstrap intervals, subgroup checks and a PRA SS1/23 model-risk mapping. The challenger did not win, and the write-up says so. |
| **[Live Credit Risk](https://github.com/ChrishA-tech/live-credit-risk)** | US credit-card delinquency forecasting with a chronological holdout, paired block bootstrap and an explicit advancement rule the challenger failed. |

### Agents, evaluation and data products

| Project | What to look at |
| --- | --- |
| **[AI Model Validation Toolkit](https://github.com/ChrishA-tech/ai-model-validation-toolkit)** | Champion and challenger validation on 30,000 real credit records: XGBoost, LightGBM, CatBoost, PyTorch and TensorFlow compared on the same held-out split, with calibration, drift, fairness, stress tests, TreeSHAP, a model card and a risk register. 109 tests, 93% coverage, CI. |
| **[Delivery Agent Evals](https://github.com/ChrishA-tech/delivery-agent-evals)** | User-facing delivery agent with routing evaluation, guardrails, human handover and a ship gate that rose from 0.7857 to 1.0, grounded in live Environment Agency flood data and GOV.UK bank holidays. 12 tests, CI. |
| **[Enterprise Workflow Agent](https://github.com/ChrishA-tech/enterprise-workflow-agent)** | TypeScript HR and finance workflows with approval routing, segregation of duties and an audit log, grounded in live GOV.UK guidance, bank holidays and exchange rates. 9 tests, CI. |
| **[Markets Data Product](https://github.com/ChrishA-tech/markets-data-product)** | Product specification, metrics tree and experiment design for a rates data product, with live ECB reference rates passing completeness and duplicate checks. 6 tests, CI. |
| **[Coding Agent Rollout Evals](https://github.com/ChrishA-tech/coding-agent-rollout-evals)** | Rollout readiness scoring for coding agents on real public repositories, with guardrail checks on real diffs and a GO, PILOT or NO-GO gate with reasons. 16 tests, CI. |
| **[Sourcing Intake Agent](https://github.com/ChrishA-tech/sourcing-intake-agent)** | Procurement intake agent grounded in live UK Contracts Finder data, with policy checks, guardrails and an audit trail. 54 tests, 92.6% coverage, CI. |
| **[Lakehouse Medallion Pipeline](https://github.com/ChrishA-tech/lakehouse-medallion-pipeline)** | Bronze, silver and gold medallion pipeline on live Open-Meteo and GOV.UK data, with Delta-format tables and data quality gates. 26 tests, 93% coverage, CI. |
| **[Exploited Vulnerability Telemetry](https://github.com/ChrishA-tech/exploited-vulnerability-telemetry)** | Streaming-style cyber threat telemetry on live CISA KEV and FIRST EPSS data. |
| **[Document Extraction Evals](https://github.com/ChrishA-tech/document-extraction-evals)** | Live document extraction and validation evaluation on real public PDFs. |
| **[Vet Safety Daily Automation](https://github.com/ChrishA-tech/vet-safety-daily-automation)** | TypeScript daily automation over live openFDA animal adverse event reports. |

### Featured projects

**Flagship project · VoltFlex UK.** Compare a rolling charging optimiser with an earliest-charge baseline across 84 reproducible simulated cases. The dashboard shows where the optimiser loses and lets you export the selected results. [Open the replay](https://chrisha-tech.github.io/replay/?project=voltflex-uk) · [View VoltFlex on GitHub](https://github.com/ChrishA-tech/voltflex-uk).

The [interactive portfolio](https://chrisha-tech.github.io/replay/) also covers housing retrofit, rail reliability, river monitoring, crops and hospital pressure. Each project documents its data provenance and failure cases.

<p align="center">
  <a href="https://github.com/ChrishA-tech/fraud-azureml"><img src="p-fraud-azureml.svg" width="49%" alt="Fraud Detection on Azure ML"/></a>
  <a href="https://github.com/ChrishA-tech/filings-analyst-agent"><img src="p-filings.svg" width="49%" alt="Filings Analyst Agent"/></a>
  <a href="https://github.com/ChrishA-tech/fraud-lakehouse"><img src="p-lakehouse.svg" width="49%" alt="Fraud Lakehouse"/></a>
  <a href="https://github.com/ChrishA-tech/patient-feedback-analyser"><img src="p-patient.svg" width="49%" alt="Patient Feedback Analyser"/></a>
  <a href="https://github.com/ChrishA-tech/uk-cpi-forecasting"><img src="p-cpi.svg" width="49%" alt="UK CPI and Brent Forecasting"/></a>
  <a href="https://github.com/ChrishA-tech/rag-pro"><img src="p-ragpro.svg" width="49%" alt="RAG Pro"/></a>
</p>

### Project highlights

| Project | What to look at |
| --- | --- |
| **[HandoverWatch NW](https://github.com/ChrishA-tech/handoverwatch-nw)** | Ambulance handover delays and time to assessment and treatment across 19 North West NHS trusts, with a held-out forecast benchmark. [Open the dashboard](https://chrisha-tech.github.io/handoverwatch/). |
| **[Patient Feedback Analyser](https://github.com/ChrishA-tech/patient-feedback-analyser)** | Sentiment classification, entity extraction and complaint themes across 215,063 public drug reviews. Reports local benchmarks and tracks the pending SageMaker run. |
| **[Retail Demand Copilot](https://github.com/ChrishA-tech/retail-demand-copilot)** | Demand forecasting and inventory decisions evaluated on 1.07 million order lines. |
| **[Customer Retention & Lifetime Value](https://github.com/ChrishA-tech/customer-retention-clv)** | Churn x expected-spend targeting captures 43.5% of churn-lost revenue in the top 500 contacts vs 10.2% random, with BG/NBD lifetime value, calibration reporting and a follow-up trial design. |
| **[Growth Experimentation Platform](https://github.com/ChrishA-tech/growth-experimentation-platform)** | dbt SQL funnel models and an onboarding experiment measuring activation. |
| **[MLOps Platform](https://github.com/ChrishA-tech/mlops-platform)** | Model registry, Kubernetes serving, drift monitoring and CI/CD. |

### Project directory

**UK open data and forecasting**

[GridGuard UK](https://github.com/ChrishA-tech/gridguard-uk) · [RailPulse UK](https://github.com/ChrishA-tech/railpulse-uk) · [AquaSentinel UK](https://github.com/ChrishA-tech/aquasentinel-uk) · [HarvestShield UK](https://github.com/ChrishA-tech/harvestshield-uk) · [AE-Watch UK](https://github.com/ChrishA-tech/ae-watch-uk) · [Brent Oil Forecasting](https://github.com/ChrishA-tech/oil-price-forecasting) · [Macro Forecast Agent](https://github.com/ChrishA-tech/macro-forecast-agent) · [Football Forecasting](https://github.com/ChrishA-tech/football-forecasting) · [Geographic Data Science Lab](https://github.com/ChrishA-tech/Geographic-Data-Science-Lab)

**Retail and customer analytics**

[Customer Retention & CLV](https://github.com/ChrishA-tech/customer-retention-clv) · [Email Uplift Targeting](https://github.com/ChrishA-tech/email-uplift-targeting) · [Review Insights RAG](https://github.com/ChrishA-tech/review-insights-rag) · [E-commerce ML Platform](https://github.com/ChrishA-tech/ecomm-ml-platform)

**Data engineering and ML systems**

[Log Analytics Pipeline](https://github.com/ChrishA-tech/log-analytics-pipeline) · [Data Quality Monitoring](https://github.com/ChrishA-tech/data-quality-monitoring) · [dbt Orders Data Quality](https://github.com/ChrishA-tech/dbt-orders-dq) · [ML Serving on Kubernetes](https://github.com/ChrishA-tech/mlserve-k8s) · [Deep Learning Suite](https://github.com/ChrishA-tech/deep-learning-suite) · [Garment Vision Evaluation](https://github.com/ChrishA-tech/garment-vision-eval) · [QLoRA Fine-tuning Pipeline](https://github.com/ChrishA-tech/qlora-finetune-pipeline) · [LangGraph Prompt Guard](https://github.com/ChrishA-tech/langgraph-prompt-guard) · [LLM Prompt Guard](https://github.com/ChrishA-tech/llm-prompt-guard)

**Finance and insurance**

[Lending Strategy Lab](https://github.com/ChrishA-tech/lending-strategy-lab) · [Credit Risk in R](https://github.com/ChrishA-tech/r-credit-risk) · [TensorFlow Credit Validation](https://github.com/ChrishA-tech/tensorflow-credit-validation) · [Live Credit Risk](https://github.com/ChrishA-tech/live-credit-risk) · [Fraud Detection](https://github.com/ChrishA-tech/fraud-detection) · [FinRisk Service](https://github.com/ChrishA-tech/finrisk-service) · [Insurance Operations Automation](https://github.com/ChrishA-tech/insurance-ops-automation) · [Bending Spoons Financial Analysis](https://github.com/ChrishA-tech/bending-spoons-financial-analysis) · [Model Grid](https://github.com/ChrishA-tech/model-grid)

**Apps and developer tools**

[Propeller React App](https://github.com/ChrishA-tech/propeller-react-app) · [LeetForge](https://github.com/ChrishA-tech/leetforge) · [Portfolio source](https://github.com/ChrishA-tech/chrisha-tech.github.io)

### Stack

<p align="center"><img src="stack.svg" alt="Tech stack" width="100%"/></p>

<p align="center"><sub>Open to Data Scientist, Machine Learning Engineer and AI Engineer roles in the UK. Based in Liverpool, open to relocating.</sub></p>
