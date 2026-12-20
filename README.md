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

### Credit, CLV and causal inference

| Project | What to look at |
| --- | --- |
| **[Bayesian Insurance Pricing Lab](https://github.com/ChrishA-tech/bayesian-insurance-pricing-lab)** | Frequency-severity motor pricing on 678,011 real historical policies fetched live at run time: Poisson and Gamma GLMs fitted by IRLS from scratch, pure premium Gini 0.3718, top decile lift 4.225, and an empirical Bayes credibility layer with 95 percent credible intervals, prior sensitivity, and calibration and fairness audits. Historical French data labelled plainly, no UK insurer or Radar and Emblem claim. Tests and CI. |
| **[Lending Strategy Lab](https://github.com/ChrishA-tech/lending-strategy-lab)** | Credit-risk backtest on 179,235 real Bondora loans: vintage default forecasts, loan NPV, payment-capped approval and break-even pricing. Calibration reported honestly, including where the model overpredicts defaults and is not yet suitable for setting real loan prices. |
| **[Customer Retention & Lifetime Value](https://github.com/ChrishA-tech/customer-retention-clv)** | BG/NBD lifetime value and out-of-time churn modelling. Ranking by churn risk x predicted spend captures 43.5% of churn-lost revenue in the top 500 contacts, vs 10.2% under random selection. Brier score, calibration error and drift reported; retention trial sized at 1,363 customers per arm. Tests and CI. |
| **[Email Uplift Targeting](https://github.com/ChrishA-tech/email-uplift-targeting)** | Causal uplift on a real 64,000-customer randomised test: S-, T- and X-learners benchmarked on held-out Qini, inverse-propensity policy evaluation, and the honest result that no targeting policy significantly beats mailing everyone. Tests and CI. |
| **[Credit Risk in R](https://github.com/ChrishA-tech/r-credit-risk)** | Logistic, glmnet and GAM models with a cost-sensitive decision threshold: 21% lower expected error costs with a training-chosen threshold under a 5:1 cost matrix. Tests and CI. |
| **[TensorFlow Credit Validation](https://github.com/ChrishA-tech/tensorflow-credit-validation)** | Challenger validation done properly: TensorFlow vs logistic regression, calibration bins, bootstrap intervals, subgroup checks and a PRA SS1/23 model-risk mapping. The challenger did not win, and the write-up says so. |
| **[Live Credit Risk](https://github.com/ChrishA-tech/live-credit-risk)** | US credit-card delinquency forecasting with a chronological holdout, paired block bootstrap and an explicit advancement rule the challenger failed. |

### Agents, evaluation and data products

| Project | What to look at |
| --- | --- |
| **[Live arXiv Recommender](https://github.com/ChrishA-tech/live-arxiv-recommender)** | Content-based paper recommender over the live arXiv catalogue, TF-IDF cosine similarity from scratch, evaluated honestly against recency and category-popularity baselines: content NDCG@10 0.5506 against recency 0.3963, with the popularity baseline ahead at 0.5898 for a stated proxy-alignment reason, plus cold-start slices. No click or citation data invented. 27 tests, CI. |
| **[Azure Fabric SSIS Migration Pack](https://github.com/ChrishA-tech/azure-fabric-ssis-migration-pack)** | One data load authored three ways - SSIS package, Azure Data Factory pipeline and Microsoft Fabric Lakehouse definitions - with Bicep templates, managed identity, no secrets, a migration runbook and cost guardrails. Local validator: 128 checks, 0 problems, 16 tests, CI. Authored and structure-validated only, honestly not deployed and not executed. |
| **[Agent Evals - Data Analyst Agent](https://github.com/ChrishA-tech/agent-evals-data-analyst)** | Deterministic data analyst agent over live Frankfurter exchange rates, with citation on every supported answer and explicit refusal on unsupported questions. Regression harness: version 1 pass rate 0.4 to version 2 pass rate 1.0 on 5 live-generated cases, gate PASS. [Live page](https://chrisha-tech.github.io/agent-evals-data-analyst/). 5 tests, CI. |
| **[Waymo Safety Claim Check](https://github.com/ChrishA-tech/waymo-safety-claim-check)** | A published Waymo safety claim checked against its official source on every run, with implied crash rates backed out and sensitivity to benchmark under-reporting. Verdict: supported as published, with caveats. One-page memo in Markdown and PDF in outputs. Tests and CI. |
| **[Shareable Live Data Audit Skill](https://github.com/ChrishA-tech/shareable-live-data-audit-skill)** | A reusable skill and mechanical audit for any repository that claims live or real data: source, retrieval, error handling, error analysis, licence, CI and tests checked honestly before sharing or citing. Verified on real repositories, including its own 10 of 10 after fixes. Tests and CI. |
| **[Spending Insights - Live](https://github.com/ChrishA-tech/spending-insights-live)** | Spending analysis over live UK Contracts Finder procurement notices: 100 notices, 94 with a value, 6 percent missing value counted as missing and never as zero, median GBP 160,798. Public procurement data only, no internal company spending claimed. 2 tests, CI. |
| **[Carbon Dashboard - Live](https://github.com/ChrishA-tech/carbon-dashboard-live)** | Interactive dashboard of live GB carbon intensity and generation mix, fetched in the browser at view time with no stored or sample data. [Live page](https://chrisha-tech.github.io/carbon-dashboard-live/). Python summary produces the same result as JSON. 2 tests, CI. |
| **[Secure API Proxy](https://github.com/ChrishA-tech/secure-api-proxy)** | Small secure proxy in front of a live exchange-rate API: API-key authentication from the environment only, one allowlisted upstream path, per-client rate limiting and response filtering so secrets never leak. Live smoke test: 401 without a key, live rates with a key, 404 on unknown paths. 2 tests, CI. |
| **[Developer Ecosystem - Live](https://github.com/ChrishA-tech/developer-ecosystem-live)** | Live developer ecosystem signals from the GitHub public API: public repository counts and top repositories for six languages. Counts measure public activity, not developer attitudes, and no survey is claimed. 1 test, CI. |
| **[Budget Gap Analyser](https://github.com/ChrishA-tech/budget-gap-analyser)** | Budget gap analysis from live World Bank indicators: UK central government debt 131.59 percent of GDP in 2025, gap to a 100 percent target about 1.266 trillion US dollars at latest GDP, with a 9 billion scenario tested as 0.711 percent of that gap. No internal budget dataset claimed. 1 test, CI. |
| **[Open Data Insight Dashboard](https://github.com/ChrishA-tech/open-data-insight-dashboard)** | Live UK Police street-crime dashboard for Liverpool centre: 1,437 records for October 2026, violent crime 33.47 percent, outcome coverage 90.88 percent, quality checks, HTML and JSON outputs, named errors with retry and no fallback data. Tests and CI. |
| **[NHS Fingertips Insights](https://github.com/ChrishA-tech/nhs-fingertips-insights)** | OHID Fingertips healthy life expectancy, Liverpool versus England: males 55.8 versus 60.9 years, females 56.7 versus 61.3 years, with deduplication, breakdown-row exclusion, dashboard, JSON and CSV outputs. Tests and CI. |
| **[StatsWales Medallion Pipeline](https://github.com/ChrishA-tech/statswales-medallion-pipeline)** | Bronze, silver and gold pipeline over live StatsWales data: 8,602 bronze rows, 8,568 silver rows, 34 quarantined nulls, quality gates and a lineage manifest. Fabric-style design, honestly not Microsoft Fabric. Tests and CI. |
| **[Long-Running Agent Harness](https://github.com/ChrishA-tech/long-running-agent-harness)** | Checkpoint and resume harness with step budget, idempotency keys, retry backoff and an append-only audit log, run over live GOV.UK bank holidays and Frankfurter exchange rates. Simulated crash and resume labelled plainly. Tests and CI. |
| **[Voice AI Eval Harness](https://github.com/ChrishA-tech/voice-ai-eval-harness)** | Transcript evaluation for task success, latency percentiles, barge-in handling, repetition and groundedness of quoted numbers, with a regression gate. Fixture transcripts labelled as fixtures, no real calls claimed. Tests and CI. |
| **[ASR WER Slices](https://github.com/ChrishA-tech/asr-wer-slices)** | Word and character error rate with alignment slices by accent, noise and domain tags, plus confidence calibration buckets, over 20 real LibriSpeech reference transcripts fetched live. Hypotheses labelled as fixtures, no ASR model run claimed. Tests and CI. |
| **[On-Device LLM Eval (Swift)](https://github.com/ChrishA-tech/ondevice-llm-eval-swift)** | Dependency-free Swift package for evaluating on-device language models: labelled cases, deterministic exact-match and token F1 scoring, latency percentiles, sliced error analysis by tag and a regression gate that fails CI when quality drops versus baseline. CoreML adapter boundary compile-checked on macOS in CI. Honest scope: no model weights bundled, no Apple device used, adapter not exercised against a real CoreML LLM. CI on macOS and Ubuntu. |
| **[Transit Support Agent](https://github.com/ChrishA-tech/transit-support-agent)** | Customer-facing transit support agent with deterministic retrieval over live TfL line status, typed React and TypeScript UI with validated API client and pure chat state, MCP server over the same live feed, clarify and handover policy and a 62-case evaluation harness. Retrieval top-1 100 percent, grounded with citation 100 percent, handover accuracy 100 percent on the verified live run. 26 tests, CI green. |
| **[Operations Cost Intelligence](https://github.com/ChrishA-tech/operations-cost-intelligence)** | Live GB carbon intensity joined with Liverpool weather in DuckDB SQL: 673 half-hourly periods, 5 of 5 quality gates passed, forecasting backtests with moving average MAE 29.00 against seasonal naive 37.51, anomaly detection and Power BI-ready CSV exports. Cost index is unitless, not money. 10 tests, 80 percent coverage, CI. |
| **[Filings Knowledge Graph](https://github.com/ChrishA-tech/filings-knowledge-graph)** | Knowledge graph of companies, people, relationships and filing events from live SEC EDGAR data, with provenance on every edge: 104 nodes, 112 edges, source fidelity 112 of 112. AWS-ready Lambda handler, API Gateway routes, S3 and DynamoDB adapters, SAM template and Docker container image, with the Docker build checked in CI. AWS-ready, not deployed. 25 tests, CI. |
| **[UK Macro Nowcasting Lab](https://github.com/ChrishA-tech/uk-macro-nowcasting-lab)** | Next-month UK CPI inflation forecasting from live ONS and Bank of England data, with an 83-month expanding rolling-origin backtest against a naive baseline. The naive baseline won overall, MAE 0.411 pp against 0.469 pp for ridge, and the error analysis by period is published in the repo. 25 tests, 89 percent coverage, CI. |
| **[InterviewSignal](https://github.com/ChrishA-tech/InterviewSignal)** | Review interview notes against the speaker's own words: paste a labelled transcript, choose one speaker, and open any quote at its original line. A reviewer must include or exclude every excerpt before exporting the notes. Includes a 50-case evaluation and a live transcript import check. |
| **[vbench - Verifier Bench](https://github.com/ChrishA-tech/verifier-bench)** | Benchmark harness for verifiers, not models: 19 Python code tasks and 20 math tasks, mutation testing that rejected 88 of 90 single-point mutants, and contamination checks against 26,606 Python standard library files. Cross-model replication across 117 responses, with Wilson intervals. |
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
