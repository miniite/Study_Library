---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/integrations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Technology partners

**Learn page** · `partner-tools` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how you can connect technology partners to your Azure Databricks workspace so you can use third-party tools with your Databricks lakehouse data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/](https://learn.microsoft.com/en-us/azure/databricks/integrations/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks has validated integrations with various third-party solutions that allow you to work with data through Azure Databricks clusters and SQL warehouses, in many cases with low-code and no-code experiences. These solutions enable common scenarios such as data ingestion, data preparation and transformation, business intelligence (BI), and machine learning.

Databricks also includes [Partner Connect](<partner_connect.md>), a user interface that allows some of these validated solutions to integrate more quickly and easily with your Azure Databricks clusters and SQL warehouses.

## Build an integration with Azure Databricks

To learn about best practices for technology partners on building and maintaining integrations with Databricks, see the resources in the [Partner Portal](https://partners.databricks.com/s/login/).

## All Azure Databricks technology partners

For a list of all Azure Databricks partner solutions, see [Databricks Technology Partners](https://www.databricks.com/company/partners/technology). Some of these partner solutions are featured in Azure Databricks Partner Connect.

## Azure Databricks Partner Connect partners

This section lists the partner solutions that are featured in Partner Connect.

### Data ingestion

| Partner | Unity Catalog support | Steps to connect |
| --- | --- | --- |
| [Matillion logo](https://docs.matillion.com/) Matillion Data Productivity Cloud | Yes | [Connect to Informatica Cloud Data Integration](<informatica_cloud_data_integration.md>) |
| [Fivetran logo](https://fivetran.com/) Fivetran | Yes | [Connect to Fivetran using Partner Connect](<fivetran.md#partner-connect>) |
| [Hevo Data logo](https://hevodata.com/) Hevo Data | No | [Connect to Hevo Data using Partner Connect](<hevo.md#partner-connect>) |
| [Informatica logo](https://docs.informatica.com) Informatica Cloud Data Integration | Yes | [Connect to Informatica Cloud Data Integration](<informatica_cloud_data_integration.md>) |
| [Rivery logo](https://rivery.io/) Rivery | No | [Connect to Rivery using Partner Connect](<rivery.md#partner-connect>) |
| [RudderStack logo](https://www.rudderstack.com/) RudderStack | Yes | [Connect to RudderStack using Partner Connect](<rudderstack.md#partner-connect>) |
| [Snowplow logo](https://snowplow.io/) Snowplow | Yes | [Connect to Snowplow using Partner Connect](<snowplow.md#partner-connect>) |

### Data preparation and transformation

| Partner | Unity Catalog support | Steps to connect |
| --- | --- | --- |
| [dbt Labs logo](https://www.getdbt.com/) dbt Cloud | Yes | [Connect to dbt Cloud using Partner Connect](<dbt_cloud/_index.md>) |
| [Matillion logo](https://www.matillion.com/) Matillion Data Productivity Cloud | Yes | [Connect to Matillion using Partner Connect](<matillion.md#partner-connect>) |
| [Prophecy logo](https://www.prophecy.io/) Prophecy | N/A | [Connect to Prophecy using Partner Connect](<prophecy.md#partner-connect>) |

### Machine learning

| Partner | Unity Catalog support | Steps to connect |
| --- | --- | --- |
| [Dataiku logo](https://dataiku.com/) Dataiku | Yes | [Connect to Dataiku using Partner Connect](<dataiku.md#partner-connect>) |
| [John Snow Labs logo](https://www.johnsnowlabs.com) John Snow Labs | N/A | [Connect to John Snow Labs using Partner Connect](<john_snow_labs.md#partner-connect>) |
| [SuperAnnotate logo](https://superannotate.com/) SuperAnnotate | N/A | [Connect to SuperAnnotate using Partner Connect](<superannotate.md#connect-with-partner-connect>) |

### BI and visualization

| Partner | Unity Catalog support | Steps to connect |
| --- | --- | --- |
| [Hex logo](https://hex.tech/) Hex | Yes | [Connect to Hex using Partner Connect](<hex.md#partner-connect>) |
| [Power BI logo](https://powerbi.microsoft.com/) Power BI | Yes | [Connect to Azure Databricks using Partner Connect](<desktop/_index.md>) |
| [Preset logo](https://preset.io/) Preset | No | [Connect to Preset using Partner Connect](<preset.md#partner-connect>) |
| [Qlik logo](https://www.qlik.com/) Qlik Sense | - Partner Connect: No - Manual connection: Yes | [Connect to Qlik Sense using Partner Connect](<qlik_sense.md#partner-connect>) |
| [Sigma Computing logo](https://www.sigmacomputing.com/) Sigma Computing | Yes | [Connect to Sigma using Partner Connect](<sigma.md#partner-connect>) |
| [Tableau logo](https://www.tableau.com/) Tableau | Yes | [Connect Azure Databricks to Tableau Desktop using Partner Connect](<tableau/_index.md>) |

### Reverse ETL

| Partner | Unity Catalog support | Steps to connect |
| --- | --- | --- |
| [Census logo](https://getcensus.com/) Census | Yes | [Connect to Census using Partner Connect](<census.md#partner-connect>) |
| [Hightouch logo](https://hightouch.com/) Hightouch | - Partner Connect: No - Manual connection: Yes | [Connect to Hightouch using Partner Connect](<hightouch.md#partner-connect>) |

## Security

| Partner | Unity Catalog | Steps to connect |
| --- | --- | --- |
| [Privacera logo](https://www.privacera.com) Privacera | Yes | [Connect to Privacera using Partner Connect](<privacera.md#partner-connect>) |

### Data governance

| Partner | Unity Catalog support | Steps to connect |
| --- | --- | --- |
| [Anomalo logo](https://www.anomalo.com) Anomalo | Yes | [Connect to Anomalo using Partner Connect](<anomalo.md#partner-connect>) |
| [erwin logo](https://www.erwin.com) erwin Data Modeler | Yes | [Connect to erwin Data Modeler using Partner Connect](<erwin.md#partner-connect>) |
| [Lightup logo](https://www.lightup.ai) Lightup | - Partner Connect: No - Manual connection: Yes | [Connect to Lightup using Partner Connect](<lightup.md#partner-connect>) |
| [Monte Carlo logo](https://www.montecarlodata.com) Monte Carlo | - Partner Connect: Yes - Manual connection: Yes | [Connect to Monte Carlo using Partner Connect](<monte_carlo.md#partner-connect>) |

### Semantic layer

| Partner | Unity Catalog support | Steps to connect |
| --- | --- | --- |
| [AtScale logo](https://www.atscale.com/) AtScale | Yes | [Connect to AtScale using Partner Connect](<atscale.md#partner-connect>) |
| [Stardog logo](https://www.stardog.com/) Stardog | Yes | [Connect to Stardog using Partner Connect](<stardog.md#partner-connect>) |
