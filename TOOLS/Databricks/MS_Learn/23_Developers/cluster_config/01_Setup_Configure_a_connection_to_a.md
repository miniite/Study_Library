---
id: "TOOLS/Databricks/MS_Learn/23_Developers/cluster_config/01_Setup_Configure_a_connection_to_a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/cluster-config"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute configuration for Databricks Connect - Setup + Configure a connection to a cluster

[← overview](<_index.md>) · [Setup + Configure a connection to a cluster - The `DatabricksSession` class's `remote()` method →](<02_Setup_Configure_a_connection_to_a.md>) · section 1/7 of [Compute configuration for Databricks Connect](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Learn about configuring compute for Databricks Connect. Databricks Connect allows you to connect popular IDEs, notebook servers, and other custom applications to Azure Databricks clusters or serverless compute.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/cluster-config](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/cluster-config); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Setup

Before you begin, you need the following:

- Databricks Connect installed. For installation requirements, see [Databricks Connect usage requirements](<../requirements.md>).
- The Azure Databricks [workspace instance name](<../../05_Workspace_UI/workspace_details.md#workspace-url>). This is the **Server Hostname** value for your compute. See [Get connection details for an Azure Databricks compute resource](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details).
- If you are connecting to classic compute, the ID of your cluster. You can retrieve the cluster ID from the URL. See [Compute resource URL and ID](<../../05_Workspace_UI/workspace_details.md#compute-resource-url-and-id>).

There are multiple ways to configure the connection to your cluster. Databricks Connect searches for configuration properties in the following order, and uses the first configuration it finds. For advanced configuration information, see [Advanced usage of Databricks Connect](<../advanced.md>).

1. [The DatabricksSession class's remote() method](#remote-method).
2. [A Databricks configuration profile](#config-profile)
3. [The DATABRICKS\_CONFIG\_PROFILE environment variable](#config-profile-env-var)
4. [An environment variable for each configuration property](#all-env-var)
5. [A Databricks configuration profile named DEFAULT](#default-config-profile)
