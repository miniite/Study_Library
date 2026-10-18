---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/qlik"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/ingestion/qlik"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to Qlik Replicate

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/ingestion/qlik)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to set up Azure Databricks to integrate with Qlik Replicate.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/ingestion/qlik](https://learn.microsoft.com/en-us/azure/databricks/partners/ingestion/qlik); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Qlik Replicate helps you pull data from multiple data sources (Oracle, Microsoft SQL Server, SAP, mainframe and more) into Delta Lake. Replicate's automated change data capture (CDC) helps you avoid the heavy lifting of manually extracting data, transferring using an API script, chopping, staging, and importing. Qlik Compose automates the CDC into Delta Lake.

Note

For information about Qlik Sense, a solution that helps you analyze data in Delta Lake, see [Connect to Qlik Sense](<qlik_sense.md>).

For a general demonstration of Qlik Replicate Replicate, watch the following YouTube video (14 minutes).

For a demonstration of data pipelines with Qlik Replicate Replicate, see the following YouTube video (6 minutes).

Here are the steps for using Qlik Replicate with Azure Databricks.

## Step 1: Generate a Databricks personal access token

Qlik Replicate authenticates with Azure Databricks using an Azure Databricks personal access token.

Note

As a security best practice, when you authenticate with automated tools, systems, scripts, and apps, Databricks recommends that you use personal access tokens belonging to [service principals](<../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../25_Administration/manage_service_principals/_index.md>).

## Step 2: Set up a cluster to support integration needs

Qlik Replicate will write data to an Azure Data Lake Storage path and the Azure Databricks integration cluster will read data from that location. Therefore the integration cluster requires secure access to the Azure Data Lake Storage path.

### Secure access to an Azure Data Lake Storage path

To secure access to data in Azure Data Lake Storage (ADLS) you can use an Azure storage account access key (recommended) or a Microsoft Entra ID service principal.

#### Use an Azure storage account access key

You can configure a storage account access key on the integration cluster as part of the Spark configuration. Ensure that the storage account has access to the ADLS container and file system used for staging data and the ADLS container and file system where you want to write the Delta Lake tables. To configure the integration cluster to use the key, follow the steps in [Connect to Azure Data Lake Storage and Blob Storage](https://learn.microsoft.com/en-us/azure/databricks/connect/storage/azure-storage).

#### Use a Microsoft Entra ID service principal

You can configure a service principal on the Azure Databricks integration cluster as part of the Spark configuration. Ensure that the service principal has access to the ADLS container used for staging data and the ADLS container where you want to write the Delta tables. To configure the integration cluster to use the service principal, follow the steps in [Access ADLS with service principal](https://learn.microsoft.com/en-us/azure/databricks/connect/storage/azure-storage).

### Specify the cluster configuration

1. Set **Cluster Mode** to **Standard**.
2. Set **Databricks Runtime Version** to a Databricks runtime version.
3. Enable [optimized writes and auto compaction](<../21_Tables/tune_file_size/_index.md>) by adding the following properties to your [Spark configuration](<../18_Compute/configure/10_Advanced_settings.md#spark-configuration>):

   ```ini
   spark.databricks.delta.optimizeWrite.enabled true
   spark.databricks.delta.autoCompact.enabled true
   ```
4. Configure your cluster depending on your integration and scaling needs.

For cluster configuration details, see [Compute configuration reference](<../18_Compute/configure/_index.md>).

See [Get connection details for an Azure Databricks compute resource](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details) for the steps to obtain the JDBC URL and HTTP path.

## Step 3: Obtain JDBC and ODBC connection details to connect to a cluster

To connect an Azure Databricks cluster to Qlik Replicate you need the following JDBC/ODBC connection properties:

- JDBC URL
- HTTP Path

## Step 4: Configure Qlik Replicate with Azure Databricks

Go to the [Qlik](https://www.qlik.com/us/products/technology/databricks) login page and follow the instructions.

## Additional resources

[Support](https://support.qlik.com/)
