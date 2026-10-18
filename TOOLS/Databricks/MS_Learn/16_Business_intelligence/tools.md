---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/tools"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-bi/tools"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Business intelligence tools

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-bi/tools)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about built-in and third-party business intelligence tools that complement and integrate with Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-bi/tools](https://learn.microsoft.com/en-us/azure/databricks/ai-bi/tools); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article highlights business intelligence tools that integrate with Azure Databricks.

## Built-in tools

The following tools are available in the Azure Databricks UI, to users with the Databricks SQL entitlement. Users with elevated privileges can manage entitlements for other users. See [Manage entitlements](<../26_Security_compliance/entitlements.md>).

### Genie Agents

Genie Agents are conversational workspaces powered by Genie where users can ask questions about their data in natural language. Data teams can configure Genie Agents based on their organization's terminology, datasets, and trusted logic, allowing business users to go beyond dashboard reporting without requiring technical expertise or assistance.

For more details, see [Genie Agents](<../11_Genie/genie_agents.md>). To learn how to create a Genie Agent, see [Create and manage a Genie Agent](<../11_Genie/set_up/_index.md>).

### AI/BI dashboards

Databricks provides integrated dashboards for building interactive visualizations from your data. These dashboards support features like:

- Streamlined organization-wide sharing
- AI-assisted authoring
- Multi-page reporting
- Auto-generated companion Genie Agents
- Secure sharing through embedding in third-party applications

For more details, see [Dashboards](<dashboards.md>). To create your first dashboard, try [Create a dashboard](<create_dashboard/_index.md>).

## Query and visualize data using partner tools

Third-party business intelligence tools such as Tableau and Power BI can connect to Databricks, which allows you to create visualizations using familiar interfaces. The following table includes links to set up connections with various third-party tools:

| Partner | Steps to connect |
| --- | --- |
| [Hex logo](https://hex.tech/) | [Connect to Hex using Partner Connect](<../24_Technology_partners/hex.md#partner-connect>) |
| [Power BI logo](https://powerbi.microsoft.com/) | [Connect to Azure Databricks using Partner Connect](<../24_Technology_partners/desktop/_index.md>) |
| [Preset logo](https://preset.io/) | [Connect to Preset using Partner Connect](<../24_Technology_partners/preset.md#partner-connect>) |
| [Qlik logo](https://www.qlik.com/) | [Connect to Qlik Sense using Partner Connect](<../24_Technology_partners/qlik_sense.md#partner-connect>) |
| [Sigma logo](https://www.sigmacomputing.com/) | [Connect to Sigma using Partner Connect](<../24_Technology_partners/sigma.md#partner-connect>) |
| [Tableau logo](https://www.tableau.com/) | [Connect Azure Databricks to Tableau Desktop using Partner Connect](<../24_Technology_partners/tableau/_index.md>) |

To learn more about Databricks technology partners for BI and visualization tools, see [Technology partners](<../24_Technology_partners/integrations.md>). For general guidance on connecting with third-party BI and visualization tools using Partner Connect, see [Connect to BI partners using Partner Connect](<../24_Technology_partners/bi.md>).

## Connect to Azure Databricks

Azure Databricks supports integrations using Java Database Connectivity (JDBC) and Open Database Connectivity (ODBC), which are industry-standard specifications for accessing database management systems. These standards ensure secure, high-performance data connectivity across a wide range of tools and applications. Use the following resources for setup and usage instructions:

- **[Databricks ODBC Driver](<../23_Developers/odbc.md>):** Establish ODBC connections to Azure Databricks.
- **[Databricks JDBC Driver](<../23_Developers/jdbc_oss.md>):** Set up JDBC integrations with compatible tools and applications.

For a complete list of SQL development tools compatible with Azure Databricks, see [SQL connectors, libraries, drivers, APIs, and tools](<../23_Developers/sql_drivers_tools.md>).
