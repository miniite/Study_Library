---
id: "TOOLS/Databricks/Unity_Catalog/05_AI_Compliance_and_Adoption/AI_Governance"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Governing AI and ML Assets

**L4 Advanced** · [↑ AI Governance, Compliance and Adoption](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** AI governance applies Unity Catalog's controls — permissions, lineage, audit, access rules — to models, features, vector indexes and AI endpoints, so AI systems are traceable, secured and accountable like data.

### 1. The big picture
Models and generative AI create new risks: training on data you weren't allowed to use, leaking sensitive prompts or outputs, un-versioned models in production, unmanaged third-party LLM calls and runaway cost. Because UC already governs data, extending it to AI assets lets one policy plane cover tables, features, models and serving.

### 2. Core concepts and vocabulary
- **Registered model (UC)** — versioned model with grants, aliases, lineage.
- **Feature table** — governed features with lineage to source data.
- **Vector search index** — embeddings index governed as a UC asset.
- **Model Serving endpoint** — governed deployment, with permissions (`CAN QUERY`, `CAN MANAGE`).
- **AI Gateway** — layer for rate limits, guardrails, logging and usage tracking on endpoints (including external LLMs).
- **Guardrails** — input/output filters (PII, toxicity, topics).
- **Inference tables** — logged requests/responses for monitoring and audit.
- **Model lineage** — training data → run → model version → endpoint.
- **External model endpoints** — governed proxies to third-party LLMs with centralised keys.
- **Responsible AI / regulation** — fairness, transparency, documentation (e.g. EU AI Act).

### 3. How it works, step by step
1. Training data comes from governed tables; lineage links tables to the MLflow run and registered model.
2. The model is registered in UC with an owner group; `EXECUTE` and `MANAGE` privileges control use.
3. Promotion via aliases follows an approval process (tests, bias and safety evaluation).
4. Deployment on Model Serving; AI Gateway enforces rate limits, guardrails and logs requests.
5. Inference tables capture traffic; monitors check drift, quality, toxicity, cost.
6. Audit logs record who queried or changed endpoints; billing tables track spend per endpoint.
7. Retire or roll back by alias; lineage supports impact analysis when training data is withdrawn.

### 4. Worked example
```sql
GRANT EXECUTE ON MODEL prod.ml.churn TO `scoring-sp`;
GRANT APPLY TAG ON MODEL prod.ml.churn TO `ml-stewards`;
ALTER MODEL prod.ml.churn SET TAGS ('risk_tier' = 'high', 'owner' = 'ml-platform');
```
```python
# route an external LLM through governance
w.serving_endpoints.create(name="gpt-proxy", config={"served_entities": [{
   "external_model": {"name": "gpt-4o", "provider": "openai", "task": "llm/v1/chat",
        "openai_config": {"openai_api_key": "{{secrets/ai/openai_key}}"}}}]},
   ai_gateway={"rate_limits": [{"calls": 100, "renewal_period": "minute", "key": "user"}],
               "inference_table_config": {"enabled": True, "catalog_name": "prod", "schema_name": "ai_logs"}})
```
Reading it: only the scoring principal can run the model; the LLM key lives in a secret scope, not in apps; every call is rate-limited per user and logged to a governed table for audit.

### 5. Under the hood
Models are UC securables stored with artifacts in managed storage; lineage edges link training tables to model versions. Serving endpoints authenticate callers via workspace tokens/OAuth and check endpoint permissions; the gateway sits in the request path to apply limits and guardrails before and after the model. Inference tables are Delta tables written asynchronously, enabling both audit and monitoring with standard tools.

### 6. Performance and design implications
- Guardrails and logging add latency; measure and tune.
- Keep sensitive data out of prompts or mask it before inference.
- Decide log retention and access for inference tables — they contain user inputs.
- Use per-team endpoints and budgets for cost control.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| UC model privileges (`EXECUTE`, `MANAGE`) | control model use | all models |
| Aliases + approval workflow | promotion | release management |
| AI Gateway (rate limits, guardrails, logging) | endpoint governance | LLMs, public-facing |
| Inference tables | log traffic | audit, monitoring |
| Secret scopes | store third-party keys | external models |
| Tags | risk classification | compliance |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Central AI Gateway — many teams use LLMs | Prototype with synthetic data only |
| Log all inference | Inputs contain highly sensitive data without retention policy |
| Strict approval before `champion` alias | Rapid experimentation environments (separate catalog) |

### 9. Common mistakes
- API keys embedded in apps → leakage → centralised external endpoint with secrets.
- Training on ungoverned copies → no lineage → use UC tables.
- Unlogged production inference → can't audit → inference tables.
- No owner or risk tag on models → unclear accountability.
- Prompts containing PII sent to third parties → compliance breach → masking/guardrails.

### 10. 🎯 Interview kit
**30-second answer:** AI governance extends UC to models, features, vector indexes and serving endpoints: privileges, lineage from training data to endpoint, aliases for controlled promotion, AI Gateway for rate limits/guardrails/logging, and inference tables and audit for accountability.

**Structure a longer answer:** risks → governed assets → lifecycle controls → runtime controls → monitoring and compliance.

**Likely follow-ups:** *Trace a model to its data?* *Control third-party LLM usage?* *What gets logged?*

**Signals interviewers look for:** treating models as governed assets.

### 11. Check yourself
- [ ] Grant and tag a model for production use.
- [ ] Design an LLM access pattern with gateway controls.
- [ ] Use lineage to scope impact of withdrawing training data.
- [ ] List what inference tables enable.
<!-- explainer:end -->

## References

- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Governing AI › Governing AI Systems on Databricks
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Governing AI › What Is AI Governance?
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — The Modern Governance Stack › Access control for data and AI assets
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Governing AI › AI Model Lifecycle
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Governing AI › Model Training
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — About the Authors
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Governing AI › Components of an AI System
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Observability and Discoverability › Model Serving Observability
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Governing AI › Large Language Models
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Introduction to Lakehouse Architecture › AI and ML workloads

