---
id: "TOOLS/Databricks/MS_Learn/25_Administration/managed_disaster_recovery/07_Deploy_with_Databricks_Asset_Bundl"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Managed disaster recovery - Deploy with Databricks Asset Bundles and Terraform

[← Resources created by managed DR](<06_Resources_created_by_managed_DR.md>) · [Monitor replication →](<08_Monitor_replication.md>) · section 7/11 of [Managed disaster recovery](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/11)** - Use managed disaster recovery to replicate your Azure Databricks deployment across regions and fail over from the account console.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery](https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Databricks Asset Bundles](<../../23_Developers/bundles_ac2b9f.md>) (DABs) and the [Databricks Terraform provider](<../../23_Developers/terraform/_index.md>) target a workspace either by its workspace host URL, or by a combination of the [custom URL](<../custom_url.md>) of the Azure Databricks account and the workspace ID. To keep deploying to the current primary after a failover, set the host to your custom URL — the host portion of the stable URL, not the original per-workspace URL — and specify the [stable workspace ID](#stable-workspace-id) in the `workspace_id` field. Together they resolve to the current primary, so your CI/CD pipelines keep deploying to the active workspace after a failover, with no configuration change.

- **New deployments**: use the custom URL and stable workspace ID from the first deployment.
- **Existing deployments**: import the state from your previous Terraform project into a new project configured with the custom URL and stable workspace ID, then remove the previous project. Do not repoint an existing project in place — the deployment no longer recognizes the resources it created against the original per-workspace URL, so a redeploy destroys and recreates them.
- **DABs**: enable **workspace asset replication** on the failover group. A bundle stores its deployment state in the workspace, and that state reaches the new primary only as part of workspace asset replication.

Note

After a failover, the first redeploy recreates any resources that managed DR does not replicate, because they do not exist on the new primary. Replicated resources are left in place. See [Limitations](#limitations) for what managed DR does and does not replicate.
