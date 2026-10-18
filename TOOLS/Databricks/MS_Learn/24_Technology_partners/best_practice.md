---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/best_practice"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partner-connect/best-practice"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Partner Connect set up best practices

**Learn page** · `best-practice` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partner-connect/best-practice)

<!-- explainer:start -->
> **From Microsoft Learn** - Best practices for connecting technology partners through Partner Connect, including single sign-on setup, hosting considerations, and gateway cluster configuration.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partner-connect/best-practice](https://learn.microsoft.com/en-us/azure/databricks/partner-connect/best-practice); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These best practices help you connect your Azure Databricks workspace to technology partners using Partner Connect, covering single sign-on, hosting, and gateway cluster setup.

## Use single sign-on

When possible, connect your chosen technology partner to Azure Databricks using single sign-on (SSO). This lets you use security and governance controls implemented in [Unity Catalog](<../27_Unity_Catalog/unity_catalog.md>) on Azure Databricks and access audit data.

## Host partners and Azure Databricks in the same region

Try to host your technology partner and Azure Databricks as close together as possible, ideally in the same region. This minimizes network latency and might help avoid cross-region traffic costs.

## Use gateway clusters

If applicable or possible, use [gateway clusters](https://learn.microsoft.com/en-us/data-integration/gateway/service-gateway-high-availability-clusters) to connect to Azure Databricks workspaces secured with IP access lists or Private Link. This avoids single points of failure and load-balances traffic across gateways in a cluster.
