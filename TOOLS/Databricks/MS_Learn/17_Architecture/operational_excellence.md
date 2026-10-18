---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/operational_excellence"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/operational-excellence/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Operational excellence for Databricks

**Learn page** · `reference-architecture` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/operational-excellence/)

<!-- explainer:start -->
> **From Microsoft Learn** - Operational excellence principles for Azure Databricks: operate, manage, and monitor the platform with automation and observability to deliver business value.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/operational-excellence/](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/operational-excellence/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The architectural principles of the **operational excellence** pillar cover all operational processes that keep Databricks running. Operational excellence addresses the ability to operate Databricks efficiently and discusses how to operate, manage, and monitor Databricks to deliver business value.

![Operational excellence architecture diagram for Databricks.](<../_media/operational_excellence_3d6362_799555.png>)

## Principles of operational excellence

1. **Optimize build and release processes**

   Use software engineering best practices across your entire Databricks environment. Build and release using continuous integration and continuous delivery pipelines for both DevOps and MLOps.
2. **Automate deployments and workloads**

   Automating deployments and workloads for Databricks helps standardize these processes, eliminate human error, improve productivity, and provide greater repeatability. This includes using “configuration as code” to avoid configuration drift, and “infrastructure as code” to automate the provisioning of all required Databricks and cloud services.

   For ML specifically, processes should drive automation: Not every step of a process can or should be automated. People still determine the business questions, and some models will always need human oversight before deployment. Therefore, the development process is primary and each module in the process should be automated as needed. This allows incremental build-out of automation and customization.
3. **Set up monitoring, alerting, and logging**

   Workloads in Databricks typically integrate Databricks platform services and external cloud services, for example as data sources or targets. Successful execution can only occur if each service in the execution chain is functioning properly. When this is not the case, monitoring, alerting, and logging are important to detect and track problems and understand system behavior.
4. **Manage capacity and quotas**

   For any service that is launched in a cloud, take limits into account, for example access rate limits, number of instances, number of users, and memory requirements. Before designing a solution, these limits must be understood.

## Next: Best practices for operational excellence

See [Best practices for operational excellence](<best_practices_32ca30/_index.md>).
