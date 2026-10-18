---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/private_link_standard"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/private-link-standard"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure classic compute plane private connectivity to Azure Databricks

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/private-link-standard)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure Azure Private Link for classic compute plane private connectivity.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/private-link-standard](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/private-link-standard); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use Azure Private Link to create a secure **classic compute plane Private Link connection** for your Azure Databricks workspace. This connection secures traffic between clusters on the classic compute plane and core services on the Azure Databricks control plane.

- To enable hybrid access, inbound connectivity to Azure Databricks, see [Configure inbound Private Link for workspaces](<../front_end_private_connect/_index.md>).
- To connect from the serverless compute plane to Azure resources, see [Configure private connectivity to Azure resources](<../serverless_private_link/_index.md>).

## Sections (read in order)

1. [Why choose a classic compute plane Private Link connection only? + Architecture overview](<01_Why_choose_a_classic_compute_plane.md>)
2. [Option 1: Configure for a new workspace](<02_Option_1_Configure_for_a_new_works.md>)
3. [Option 2: Configure an existing workspace](<03_Option_2_Configure_an_existing_wor.md>)
4. [Shared steps](<04_Shared_steps.md>)
