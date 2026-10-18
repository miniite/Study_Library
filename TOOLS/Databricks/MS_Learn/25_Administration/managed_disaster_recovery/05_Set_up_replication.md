---
id: "TOOLS/Databricks/MS_Learn/25_Administration/managed_disaster_recovery/05_Set_up_replication"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Managed disaster recovery - Set up replication

[← Optional: stable URL](<04_Optional_stable_URL.md>) · [Resources created by managed DR →](<06_Resources_created_by_managed_DR.md>) · section 5/11 of [Managed disaster recovery](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/11)** - Use managed disaster recovery to replicate your Azure Databricks deployment across regions and fail over from the account console.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery](https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A new failover group transitions through `CREATING` → `INITIAL_REPLICATION` → `ACTIVE`. The first replication cycle copies all in-scope data to the secondary. For large workspaces, the initial workspace asset bootstrap can take up to five days. This wait is one-time. After the initial bootstrap completes, replication runs continuously.

During replication, secondary in-scope catalogs are read-only and compute is unavailable in the secondary workspace. To run validation queries without writing to the secondary, Azure Databricks recommends a separate read-only monitor workspace in the secondary region.

To create a failover group:

1. In the account console, click **Resilience**.
2. If you plan to use a stable URL, click the **Stable URLs** tab, then **Create stable URL**. Enter a name, select the current primary workspace, and create the stable URL. Point downstream clients (JDBC, ODBC, the Azure Databricks web UI, direct API requests) at the stable URL instead of the original workspace URL.
3. Click the **Failover groups** tab, then **Create failover group**.
4. Fill in the form:
   - **Failover group name**: A name you choose for the failover group.
   - **Primary workspace**: The workspace that is your primary.
   - **Secondary workspace**: The workspace in the secondary region.
   - **Replicate workspace assets** (optional): Off by default. Turn on to replicate notebooks, jobs, SQL warehouses, clusters, dashboards, files, and folders (and their ACLs) from the primary to the secondary. Requires both workspaces to have the Mission Critical add-on enabled. If you turn on workspace asset replication, Azure Databricks deletes any existing in-scope assets in the secondary when initial replication completes. Out-of-scope assets are not affected.
   - **Stable URL** (optional): The stable URL you created in step 2.
   - **Replication scope**: The catalogs to replicate. You must select a primary workspace before this field is available.
   - **Storage mappings**: For each external location that your replicated catalogs use in the primary region, add an entry that maps its storage path to the corresponding external location you created in the secondary region (see [Requirements](#requirements)). You can use `*` as a wildcard for prefix matching.
5. Click **Create failover group**.

For example, an Azure storage mapping might map `abfss://data@primary.dfs.core.windows.net/*` to `abfss://data@secondary.dfs.core.windows.net/*`.
