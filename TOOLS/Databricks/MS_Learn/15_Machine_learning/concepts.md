---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/concepts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Concepts: Data science and machine learning on Azure Databricks

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about key concepts for data science and machine learning on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Data science and machine learning (DS and ML) extract insight and build predictive models from data. DS and ML include both interactive exploration and modeling and automated production systems. Classic ML includes techniques like classification, regression, anomaly detection, forecasting, and recommendation.

Modern deep learning and AI methods are technically types of ML. This section covers deep learning. For AI, see [What is Agent Bricks?](<../13_Develop_agents/concepts/_index.md>).

## The ML lifecycle

The ML lifecycle covers the end-to-end journey from raw data to a production model and back again through monitoring and retraining. Key stages include:

1. **Scope the use case** by defining the prediction target, success metrics, and production requirements.
2. **Run exploratory data analysis (EDA)** to understand data distributions, predictive signals, and data quality issues before modeling.
3. **Prepare data and features**, managed within a feature store.
4. **Train models and track experiments**, logging experiment metadata for analysis and for deployment.
5. **Evaluate** model quality against held-out data and stakeholder criteria.
6. **Register, stage and test** models before promoting to production.
7. **Deploy to production** in real-time endpoints or batch inference jobs.
8. **Monitor and retrain** to adapt models to changing data or user behavior.

See [Machine learning lifecycle](<ml_lifecycle/_index.md>) for a guide to each stage.

## AI-assisted development and operations

Azure Databricks has Genie Code, an AI assistant integrated across notebooks and the workspace. Use it for development, debugging, and ongoing operations, drawing on its specialized knowledge of your enterprise context. See [Use Genie Code for data science](<../11_Genie/ds_agent.md>).

You can use Genie Code at every step of your workflow:

- Start with [Genie chat](<../11_Genie/chat/_index.md>) to discover relevant models, data, and features in your workspace and Unity Catalog.
- [Use Genie Code](<../11_Genie/ds_agent.md>) to prototype pipelines for featurization, model training and tuning, evaluation and deployment.
- [Analyze model serving endpoints with Genie Code](<model_serving_genie_code.md>) to diagnose and investigate issues in production.

You can also use third-party coding tools to develop and maintain ML pipelines on Azure Databricks. See [Agent skills for AI coding assistants](https://learn.microsoft.com/en-us/azure/databricks/agent-skills/).

## What is an ML platform?

An ML platform is the combined infrastructure, tooling, and governance layer that supports the full ML lifecycle, from raw data to production models. A well-designed ML platform connects data engineering, interactive data science and production ML in a single governed system.

Key components include:

- Data assets such as files, tables, processing pipelines, and feature stores
- Experimentation tools such as notebooks and visualizations, with simple collaboration and AI assistance
- Training infrastructure with customizable environments and flexible compute resources
- Deployment and monitoring infrastructure for batch and real-time serving, with production dashboards and alerts
- MLOps and governance tools for orchestration, CI/CD, lineage, access management and audit logging

Key governance capabilities include:

- Unified governance of data and ML assets. Learn more at [What is Unity Catalog?](<../27_Unity_Catalog/unity_catalog.md>).
- Unified governance of model endpoints. Learn more at [Governance for model serving endpoints (legacy)](<../12_Unity_Gateway/overview_serving_endpoints.md>).
- Unified security approach. Learn more at [Databricks AI Security](https://www.databricks.com/trust/ai-security).
- Unified administration of data and ML tooling. Learn more at [Administration](<../25_Administration/admin.md>).

Also see [Azure Databricks data science and ML capabilities](<ml_capabilities/_index.md>) and [Azure Databricks architecture](<../17_Architecture/architecture.md>).

## ML vs. deep learning vs. AI

The boundaries between machine learning (ML), deep learning (DL), and AI can be fuzzy. This guide focuses on ML and deep learning, but the following platform features support all three paradigms:

- [Model Serving](<model_serving/_index.md>) supports classic ML, deep learning, and custom AI models for both real-time and batch inference.
- [`ai_query`](<../13_Develop_agents/ai_query/_index.md>) supports SQL queries and batch inference workloads for all three paradigms.

- [AI Runtime](<ai_runtime.md>) and GPU-enabled [Databricks Runtime for Machine Learning](<databricks_runtime_ml.md>) support training and fine-tuning across all three paradigms.

- [MLflow experiment tracking](<tracking/_index.md>) tracks runs and experiments for all three paradigms.
- [Databricks AI Search](<../13_Develop_agents/ai_search/_index.md>) serves unstructured data for all three paradigms.

## Additional resources

- [Machine learning lifecycle](<ml_lifecycle/_index.md>) - ML lifecycle stages and best practices
- [Azure Databricks data science and ML capabilities](<ml_capabilities/_index.md>) - Azure Databricks ML capabilities by workflow stage
- [AI on Databricks](https://www.databricks.com/product/artificial-intelligence) - Use cases, customers, and other resources
