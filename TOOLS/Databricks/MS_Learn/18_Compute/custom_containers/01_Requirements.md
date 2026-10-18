---
id: "TOOLS/Databricks/MS_Learn/18_Compute/custom_containers/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Container Services for dedicated compute - Requirements

[← overview](<_index.md>) · [Step 1: Build your base →](<02_Step_1_Build_your_base.md>) · section 1/5 of [Databricks Container Services for dedicated compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Databricks Container Services runs compute from a custom Docker image for full control over system libraries, a locked-down environment, and Docker CI/CD.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers](https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Your Azure Databricks workspace must have Databricks Container Services [enabled](#enable).
- Your machine must be running a recent Docker daemon (one that is tested and works with Client/Server Version 18.03.0-ce) and the `docker` command must be available on your `PATH`.

## Limitations

- Databricks Runtime for Machine Learning does not support Databricks Container Services.
- To access Volumes on Databricks Container Services, add the following configuration to the compute's **Spark config** field: `spark.databricks.unityCatalog.volumes.enabled true`.
- To access federated Hive metastores on Databricks Container Services, add the following configuration to the compute's **Spark config** field: `spark.databricks.unityCatalog.hms.federation.enabled true`.
- `172.17.0.0/16` is the default IP range used by Docker. To prevent connectivity issues due to an IP conflict, avoid setting up resources in this subnet.
- Databricks Container Services doesn't support [notebook authentication](<../../23_Developers/sdk_python/_index.md>).
