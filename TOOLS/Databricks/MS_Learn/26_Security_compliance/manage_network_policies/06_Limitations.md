---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/manage_network_policies/06_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/manage-network-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage network policies for serverless egress control - Limitations

[← Check denial logs](<05_Check_denial_logs.md>) · [Next steps →](<07_Next_steps.md>) · section 6/7 of [Manage network policies for serverless egress control](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Configure and manage network policies to control outbound network connections from serverless workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/manage-network-policies](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/manage-network-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Artifact upload size**: When using MLflow's internal Databricks File System with the `dbfs:/databricks/mlflow-tracking/<experiment_id>/<run_id>/artifacts/<artifactPath>` format, artifact uploads are limited to 5GB for `log_artifact`, `log_artifacts`, and `log_model` APIs.
- **Denial log delivery for short-lived garbage collection (GC) workloads**: Denial logs from short-lived GC workloads lasting less than 120 seconds might not be delivered before the node terminates due to logging delays. Although access is still enforced, the corresponding log entry might be missing.
- **Network connectivity for Databricks SQL user-defined functions (UDFs)**: To enable network access in Databricks SQL, contact your Databricks account team.

- **Pipeline eventhook logging**: Lakeflow pipelines eventhooks that target another workspace are not logged. This applies to Eventhooks configured for both cross-region workspaces and workspaces in the same region.
- **Unity Catalog workspace binding changes**: Changes to Unity Catalog workspace bindings can take up to 24 hours to become effective. To expedite this process, add the storage bucket to the network policy. See [Workspace-catalog binding](<../../27_Unity_Catalog/workspace_catalog_binding.md>).

- **Network access across clouds**: Azure workspaces using S3 buckets used for Unity Catalog external locations are not permitted by serverless network policies.
