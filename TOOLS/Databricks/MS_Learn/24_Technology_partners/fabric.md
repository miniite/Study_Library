---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/fabric"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/fabric"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Microsoft Fabric with Azure Databricks

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/fabric)

<!-- explainer:start -->
> **From Microsoft Learn** - Compare the two Microsoft Fabric integrations with Azure Databricks and choose the right one for your workflow.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/fabric](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/fabric); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks integrates with Microsoft Fabric in two ways. Both result in Unity Catalog tables being in Fabric as a read-only mirrored catalog with no data movement. The choice is mostly about which team drives the integration.

## Choose an integration method

| Integration method | Who initiates | What gets shared | Release status |
| --- | --- | --- | --- |
| [Publish a Unity Catalog catalog to Microsoft Fabric](<fabric_publish.md>) | An Azure Databricks catalog admin runs **Catalog** > **Share** > **Publish to OneLake** on Azure Databricks. | The full catalog. | [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types) |
| [Use Microsoft Fabric to read data that is registered in Unity Catalog](<fabric_mirror.md>) | A Fabric workspace administrator selects **+ New** > **Mirrored Azure Databricks catalog** in the Fabric portal. | Selected schemas and tables, with optional auto-sync of new ones. | Generally Available |
