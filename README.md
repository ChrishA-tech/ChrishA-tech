<p align="center">
  <img src="hero.svg" alt="Chrish Pep Felix A - Data Scientist and AI / ML Engineer" width="100%"/>
</p>

<p align="center">
  <a href="https://chrisha-tech.github.io"><img src="https://img.shields.io/badge/Portfolio-chrisha--tech.github.io-5ec4f7?style=flat-square&labelColor=0b0b0f" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/chrish-pep-felix"><img src="https://img.shields.io/badge/LinkedIn-chrish--pep--felix-5ec4f7?style=flat-square&labelColor=0b0b0f&logo=linkedin" alt="LinkedIn"/></a>
  <a href="mailto:chrishpepfelixa@gmail.com"><img src="https://img.shields.io/badge/Email-chrishpepfelixa%40gmail.com-5ec4f7?style=flat-square&labelColor=0b0b0f&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

Data Scientist and AI/ML Engineer building LLM extraction and retrieval systems, agent evaluations and model validation tooling. MSc Data Science and AI at the University of Liverpool, dissertation submitted. Before that, ML extraction at Filed, reaching F1 0.94 on 200+ tax files a day, and Python data pipelines at DHL, saving 250+ hours of manual work a month. Credit risk, customer lifetime value, causal inference and calibration run through the projects below. I test every model on data it has not seen, and I publish the results that go against me too: ablations, leakage I found, baselines that won.

<p align="center"><img src="metrics.svg" alt="Headline results" width="100%"/></p>

### Featured

<p align="center">
  <a href="https://github.com/ChrishA-tech/fraud-azureml"><img src="p-fraud-azureml.svg" width="49%" alt="Fraud Detection on Azure ML"/></a>
  <a href="https://github.com/ChrishA-tech/filings-analyst-agent"><img src="p-filings.svg" width="49%" alt="Filings Analyst Agent"/></a>
  <a href="https://github.com/ChrishA-tech/fraud-lakehouse"><img src="p-lakehouse.svg" width="49%" alt="Fraud Lakehouse"/></a>
  <a href="https://github.com/ChrishA-tech/patient-feedback-analyser"><img src="p-patient.svg" width="49%" alt="Patient Feedback Analyser"/></a>
  <a href="https://github.com/ChrishA-tech/uk-cpi-forecasting"><img src="p-cpi.svg" width="49%" alt="UK CPI and Brent Forecasting"/></a>
  <a href="https://github.com/ChrishA-tech/rag-pro"><img src="p-ragpro.svg" width="49%" alt="RAG Pro"/></a>
</p>

### LLM agents, RAG and evaluation

| Project | What to look at |
| --- | --- |
| **[Filings Analyst Agent](https://github.com/ChrishA-tech/filings-analyst-agent)** | Researcher and verifier agents over SEC 10-K filings: every claim is checked against its cited passage, and the system abstains instead of guessing. 97.9% accuracy on 95 questions against XBRL ground truth. On seven unseen companies, a rule check cut last-year figures accepted as current from 10 of 31 to 1 of 31. End to end, a 3B model got 28 of 44 questions right. |
| **[vbench - Verifier Bench](https://github.com/ChrishA-tech/verifier-bench)** | Benchmark harness for verifiers, not models. Version 2 blocks nine exploits that passed 19 of 19 code tasks: 19 Python code tasks and 20 math tasks, mutation testing that rejected 88 of 90 single-point mutants, and contamination checks against 26,606 Python standard library files. Cross-model replication across 117 responses, with Wilson intervals. |
| **[Transit Support Agent](https://github.com/ChrishA-tech/transit-support-agent)** | Customer-facing transit support agent with deterministic retrieval over live TfL line status, typed React and TypeScript UI with validated API client and pure chat state, MCP server over the same live feed, evidence panel, handover summary, clarify and handover policy and a 65-case evaluation harness. Emergencies are told to call 999, and any topic other than live line status goes to a person: 43 of 43 held-out hand-written questions handled correctly. 38 unit tests and 6 live browser tests, CI green. |
| **[LangGraph Guarded Extraction](https://github.com/ChrishA-tech/langgraph-prompt-guard)** | Prompt-injection screening, schema-constrained JSON extraction with self-repair, and output checks for PII, secrets and system-prompt leakage. |
| **[LLM Prompt Guard](https://github.com/ChrishA-tech/llm-prompt-guard)** | LangGraph guardrail pipeline that scores risk on the way in and validates the response on the way out, using a canary token for prompt leakage. Blocks 9 of 15 held-out reworded attacks with no false alarms. |
| **[Document Extraction Evals](https://github.com/ChrishA-tech/document-extraction-evals)** | Live document extraction and validation evaluation on real public PDFs. |
| **[Filings Knowledge Graph](https://github.com/ChrishA-tech/filings-knowledge-graph)** | Knowledge graph of companies, people, relationships and filing events from live SEC EDGAR data, with provenance on every edge: 104 nodes, 112 edges, source fidelity 112 of 112. AWS-ready Lambda handler, API Gateway routes, S3 and DynamoDB adapters, SAM template and Docker container image, with the Docker build checked in CI. AWS-ready, not deployed. 25 tests, CI. |
| **[RAG Pro](https://github.com/ChrishA-tech/rag-pro)** | Hybrid BM25 and LSA retrieval with cited answers, a grounding check, refusals and a quality gate. nDCG@10 0.403 against 0.371 for BM25 on 112 held-out Cranfield queries. |
| **[Review Insights RAG](https://github.com/ChrishA-tech/review-insights-rag)** | 22,621 real clothing reviews: complaint odds ratios, a leak-free classifier (ROC-AUC 0.9618) and Q&A with checked citations. |
| **[Macro Forecast Agent](https://github.com/ChrishA-tech/macro-forecast-agent)** | LangGraph agent over Brent and UK CPI forecasting tools: every number in an answer must come from a tool output. |
| **[Long-Running Agent Harness](https://github.com/ChrishA-tech/long-running-agent-harness)** | Checkpoint and resume harness with step budget, idempotency keys, retry backoff and an append-only audit log, run over live GOV.UK bank holidays and Frankfurter exchange rates. Simulated crash and resume labelled plainly. Tests and CI. |
| **[Sourcing Intake Agent](https://github.com/ChrishA-tech/sourcing-intake-agent)** | Procurement intake agent grounded in live UK Contracts Finder data, with policy checks, guardrails and an audit trail. 54 tests, 92.6% coverage, CI. |
| **[Enterprise Deployment Intelligence](https://github.com/ChrishA-tech/enterprise-deployment-intelligence)** | Deployment readiness scoring from live UK public procurement notices, ending in a CIO brief with a 30-60-90 plan. |
| **[CareFlow NHS](https://github.com/ChrishA-tech/careflow-nhs)** | Agentic care-navigator concept: LangGraph and FastAPI backend and a CLI over published NHS England aggregates, with simulated patient journeys. |

### ML engineering, MLOps and data engineering

| Project | What to look at |
| --- | --- |
| **[AI Model Validation Toolkit](https://github.com/ChrishA-tech/ai-model-validation-toolkit)** | Champion and challenger validation on 30,000 real credit records: XGBoost, LightGBM, CatBoost, PyTorch and TensorFlow compared on the same held-out split, with calibration, drift, fairness, stress tests, TreeSHAP, a model card and a risk register. 113 tests, 91% coverage, CI. |
| **[Fraud Detection on Azure ML](https://github.com/ChrishA-tech/fraud-azureml)** | Pipeline job, MLflow, model registry and a managed online endpoint over 6.36M simulated PaySim transactions. PR-AUC 0.993 on the held-out period, an upper bound for real payments. |
| **[Fraud Lakehouse](https://github.com/ChrishA-tech/fraud-lakehouse)** | Databricks medallion pipeline over simulated PaySim transactions, with Delta tables, Unity Catalog masking, XGBoost with SHAP, MLflow and an A/B simulation on a fraud rule. |
| **[Garment Vision Eval](https://github.com/ChrishA-tech/garment-vision-eval)** | Zero-shot vs probe vs fine-tuned vision models on catalogue photos: leakage-free test set, calibration, robustness, a regression gate in CI and ONNX serving with FastAPI and Docker. |
| **[QLoRA Fine-tuning Pipeline](https://github.com/ChrishA-tech/qlora-finetune-pipeline)** | 4-bit QLoRA fine-tuning for schema-constrained extraction on synthetic data, evaluated against the base model and served offline in Docker. |
| **[LLM Serving Benchmark](https://github.com/ChrishA-tech/llm-serving-bench)** | Latency, time to first token, throughput and cost harness for OpenAI-compatible endpoints. Published results are from a laptop, stated plainly. |
| **[MLOps Platform](https://github.com/ChrishA-tech/mlops-platform)** | Model registry, Kubernetes serving, drift monitoring and CI/CD. |
| **[Lakehouse Medallion Pipeline](https://github.com/ChrishA-tech/lakehouse-medallion-pipeline)** | Bronze, silver and gold medallion pipeline on live Open-Meteo and GOV.UK data, with Delta-format tables and data quality gates. 32 tests, 93% coverage, CI. |
| **[Kafka Grid Pulse UK](https://github.com/ChrishA-tech/kafka-grid-pulse-uk)** | Containerised producer, Kafka consumer and HTTP service over live GB carbon intensity, with a replayable event stream. |

### Data science: customers, credit, causal inference and forecasting

| Project | What to look at |
| --- | --- |
| **[Retail Demand Copilot](https://github.com/ChrishA-tech/retail-demand-copilot)** | Demand forecasts turned into order quantities on 1.07 million order lines: £381 a week cheaper than a tuned moving-average policy on held-out weeks (95% CI £101 to £661, assumed cost rates). |
| **[Customer Retention & Lifetime Value](https://github.com/ChrishA-tech/customer-retention-clv)** | BG/NBD lifetime value and out-of-time churn modelling. Ranking by churn risk x predicted spend captures 43.5% of churn-lost revenue in the top 500 contacts, vs 10.2% under random selection. Brier score, calibration error and drift reported; retention trial sized at 1,363 customers per arm. Tests and CI. |
| **[Email Uplift Targeting](https://github.com/ChrishA-tech/email-uplift-targeting)** | Causal uplift on a real 64,000-customer randomised test: S-, T- and X-learners benchmarked on held-out Qini, inverse-propensity policy evaluation, and the honest result that no targeting policy significantly beats mailing everyone. Tests and CI. |
| **[Growth Experimentation Platform](https://github.com/ChrishA-tech/growth-experimentation-platform)** | How often do experiment methods raise false alarms on real time-series data? 74 percent when half hours are treated as independent, 5 percent when testing by day, and CUPED lifts detection from 52 to 78 percent. Live grid data, dbt models. |
| **[Lending Strategy Lab](https://github.com/ChrishA-tech/lending-strategy-lab)** | Credit-risk backtest on 179,235 real Bondora loans: vintage default forecasts, loan NPV, payment-capped approval and break-even pricing. Calibration reported honestly, including where the model overpredicts defaults and is not yet suitable for setting real loan prices. |
| **[Bayesian Insurance Pricing Lab](https://github.com/ChrishA-tech/bayesian-insurance-pricing-lab)** | Frequency-severity motor pricing on 678,011 real historical policies fetched live at run time: Poisson and Gamma GLMs fitted by IRLS from scratch, pure premium Gini 0.3718, top decile lift 4.225, and an empirical Bayes credibility layer with 95 percent credible intervals, prior sensitivity, and calibration and fairness audits. Historical French data labelled plainly, no UK insurer or Radar and Emblem claim. Tests and CI. |
| **[Patient Feedback Analyser](https://github.com/ChrishA-tech/patient-feedback-analyser)** | Sentiment classification, entity extraction and complaint themes across 215,063 public drug reviews. Reports local benchmarks and tracks the pending SageMaker run. |
| **[Live arXiv Recommender](https://github.com/ChrishA-tech/live-arxiv-recommender)** | Content-based paper recommender over the live arXiv catalogue, TF-IDF cosine similarity from scratch, evaluated honestly against recency and category-popularity baselines: content NDCG@10 0.5506 against recency 0.3963, with the popularity baseline ahead at 0.5898 for a stated proxy-alignment reason, plus cold-start slices. No click or citation data invented. 27 tests, CI. |
| **[UK CPI Forecasting](https://github.com/ChrishA-tech/uk-cpi-forecasting)** | AR, ARX and hybrid RL with FinBERT against a no-change benchmark over 60 rolling origins with Diebold-Mariano tests. |
| **[UK Macro Nowcasting Lab](https://github.com/ChrishA-tech/uk-macro-nowcasting-lab)** | Next-month UK CPI inflation forecasting from live ONS and Bank of England data, with an 83-month expanding rolling-origin backtest against a naive baseline. The naive baseline won overall, MAE 0.411 pp against 0.469 pp for ridge, and the error analysis by period is published in the repo. 25 tests, 89 percent coverage, CI. |
| **[Brent Oil Forecasting](https://github.com/ChrishA-tech/oil-price-forecasting)** | AR(12) and alternatives on real monthly prices with rolling-origin backtests; 0.87x naive RMSE at 12 months. |
| **[Football Forecasting](https://github.com/ChrishA-tech/football-forecasting)** | Elo, Dixon-Coles, LightGBM and Monte Carlo over 5,700 Premier League matches with leak-free walk-forward testing. |
| **[Bending Spoons Financial Analysis](https://github.com/ChrishA-tech/bending-spoons-financial-analysis)** | SEC filings turned into one sourced financial table and a memo on growth, margins, cash, debt and guidance. |

### UK public data products

| Project | What to look at |
| --- | --- |
| **[AE-Watch UK](https://github.com/ChrishA-tech/ae-watch-uk)** | Live NHS England A&E statistics, April 2024 to November 2026, with a held-out forecast test. The model beat every baseline on attendances (MAPE 1.95% against 2.75%) but lost to last month's value on the 4-hour measure. |
| **[VoltFlex UK](https://github.com/ChrishA-tech/voltflex-uk)** | Multi-agent charging simulation: 200 simulated homes on live GB grid data cut measured CO2 by 25.5 percent over 34 nights within a shared 300 kW feeder limit, planning only on what was known beforehand. Also EV and battery dispatch against live tariff APIs, with conformal forecasting, a policy-gradient optimiser and a guarded LangGraph copilot. |
| **[HandoverWatch NW](https://github.com/ChrishA-tech/handoverwatch-nw)** | Ambulance handover delays and time to assessment and treatment across 19 North West NHS trusts, with a held-out forecast benchmark. [Open the dashboard](https://chrisha-tech.github.io/handoverwatch/). |
| **[Operations Cost Intelligence](https://github.com/ChrishA-tech/operations-cost-intelligence)** | Live GB carbon intensity joined with Liverpool weather in DuckDB SQL: 673 half-hourly periods, 5 of 5 quality gates passed, forecasting backtests with moving average MAE 29.00 against seasonal naive 37.51, anomaly detection and Power BI-ready CSV exports. Cost index is unitless, not money. 51 tests, 88 percent coverage, CI. |

[Live replay demos](https://chrisha-tech.github.io/replay/) and the [portfolio](https://chrisha-tech.github.io) show the dashboards, including where the models lose.

### Stack

<p align="center"><img src="stack.svg" alt="Tech stack" width="100%"/></p>

<p align="center"><sub>Open to AI/ML Engineer, Machine Learning Engineer, Data Scientist, Applied AI Engineer, Forward Deployed Engineer and Data Analyst roles in the UK. Based in Liverpool, open to relocating.</sub></p>
