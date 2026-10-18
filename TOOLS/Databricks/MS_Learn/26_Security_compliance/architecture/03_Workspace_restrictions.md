---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/architecture/03_Workspace_restrictions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/data-exfiltration-protection/architecture"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data exfiltration protection architecture - Workspace restrictions

[← Data governance controls](<02_Data_governance_controls.md>) · [Monitoring and detection →](<04_Monitoring_and_detection.md>) · section 3/5 of [Data exfiltration protection architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - End-to-end AWS and Azure reference architectures that implement network-level data exfiltration protection for Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/data-exfiltration-protection/architecture](https://learn.microsoft.com/en-us/azure/databricks/security/network/data-exfiltration-protection/architecture); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Workspace admin settings control data download and export paths through the Azure Databricks UI. Disable these settings to prevent users from extracting data through the workspace interface.

| Setting | Risk mitigated |
| --- | --- |
| Disable notebook results download | Users downloading query results to local machines |
| Disable volume files download | Users downloading volume files to local machines |
| Disable notebook and file exporting | Users exporting notebooks or files from the workspace |
| Disable SQL results download | Users downloading SQL query results |
| Disable MLflow run artifact download | Users downloading MLflow experiment artifacts |
| Disable results table clipboard | Users copying tabular data to the clipboard |

Configure these settings in the workspace admin console under security settings. See [Manage your workspace](<../../25_Administration/workspace_settings.md>).
