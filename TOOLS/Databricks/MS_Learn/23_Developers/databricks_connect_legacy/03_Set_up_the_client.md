---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_connect_legacy/03_Set_up_the_client"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Connect for Databricks Runtime 12.2 LTS and below - Set up the client

[← Requirements](<02_Requirements.md>) · [Use Databricks Connect - In this section: →](<04_Use_Databricks_Connect_In_this_sec.md>) · section 3/20 of [Databricks Connect for Databricks Runtime 12.2 LTS and below](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/20)** - Learn how to use Databricks Connect to connect your favorite IDE, notebook server, or custom applications to Azure Databricks clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Complete the following steps to set up the local client for Databricks Connect.

Note

Before you begin to set up the local Databricks Connect client, you must [meet the requirements](#requirements-legacy) for Databricks Connect.

### Step 1: Install the Databricks Connect client

1. With your virtual environment activated, uninstall PySpark, if it is already installed, by running the `uninstall` command. This is required because the `databricks-connect` package conflicts with PySpark. For details, see [Conflicting PySpark installations](#conflicting-pyspark-installations-legacy). To check whether PySpark is already installed, run the `show` command.

   ```bash
   # Is PySpark already installed?
   pip3 show pyspark

   # Uninstall PySpark
   pip3 uninstall pyspark
   ```
2. With your virtual environment still activated, install the Databricks Connect client by running the `install` command. Use the `--upgrade` option to upgrade any existing client installation to the specified version.

   ```bash
   pip3 install --upgrade "databricks-connect==12.2.*"  # Or X.Y.* to match your cluster version.
   ```

   Note

   Databricks recommends that you append the “dot-asterisk” notation to specify `databricks-connect==X.Y.*` instead of `databricks-connect=X.Y`, to make sure that the most recent package is installed.

### Step 2: Configure connection properties

1. Collect the following configuration properties.

   - The Azure Databricks [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>). This is also the same as `https://` followed by the **Server Hostname** value for your cluster; see [Get connection details for an Azure Databricks compute resource](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details).
   - Your Azure Databricks [personal access token](<../pat/_index.md>) or [Microsoft Entra ID (formerly Azure Active Directory) token](<../auth.md>).

     - For [Azure Data Lake Storage (ADLS) credential passthrough](https://learn.microsoft.com/en-us/azure/databricks/archive/credential-passthrough/adls-passthrough), you must use a Microsoft Entra ID token. Microsoft Entra ID credential passthrough is supported only on Standard clusters running Databricks Runtime 7.3 LTS and above, and is not compatible with service principal authentication.
     - For more information about authentication with Microsoft Entra ID tokens, see [Authentication using Microsoft Entra ID tokens](#aad-tokens).
   - The ID of your classic compute. You can obtain the classic compute ID from the URL. Here the ID is `1108-201635-xxxxxxxx`. See also [Compute resource URL and ID](<../../05_Workspace_UI/workspace_details.md#compute-resource-url-and-id>).

     ![Cluster ID 4](<../../_media/cluster_id_azure_d4aa9e_2fca78.png>)
   - The unique organization ID for your workspace. See [Get identifiers for workspace objects](<../../05_Workspace_UI/workspace_details.md>).
   - The port that Databricks Connect connects to on your cluster. The default port is `15001`. If your cluster is configured to use a different port, such as `8787` which was given in previous instructions for Azure Databricks, use the configured port number.
2. Configure the connection as follows.

   You can use the CLI, SQL configs, or environment variables. The precedence of configuration methods from highest to lowest is: SQL config keys, CLI, and environment variables.

   - CLI

     1. Run `databricks-connect`.

        ```bash
        databricks-connect configure
        ```

        The license displays:

        ```
        Copyright (2018) Databricks, Inc.

        This library (the "Software") may not be used except in connection with the
        Licensee's use of the Databricks Platform Services pursuant to an Agreement
          ...
        ```
     2. Accept the license and supply configuration values. For **Databricks Host** and **Databricks Token**, enter the workspace URL and the personal access token you noted in Step 1.

        ```
        Do you accept the above agreement? [y/N] y
        Set new config values (leave input empty to accept default):
        Databricks Host [no current value, must start with https://]: <databricks-url>
        Databricks Token [no current value]: <databricks-token>
        Cluster ID (e.g., 0921-001415-jelly628) [no current value]: <cluster-id>
        Org ID (Azure-only, see ?o=orgId in URL) [0]: <org-id>
        Port [15001]: <port>
        ```

        If you get a message that the Microsoft Entra ID token is too long, you can leave the **Databricks Token** field empty and manually enter the token in `~/.databricks-connect`.
   - SQL configs or environment variables. The following table shows the SQL config keys and the environment variables that correspond to the configuration properties you noted in Step 1. To set a SQL config key, use `sql("set config=value")`. For example: `sql("set spark.databricks.service.clusterId=0304-201045-abcdefgh")`.

     | Parameter | SQL config key | Environment variable name |
     | --- | --- | --- |
     | Databricks Host | spark.databricks.service.address | DATABRICKS\_ADDRESS |
     | Databricks Token | spark.databricks.service.token | DATABRICKS\_API\_TOKEN |
     | Cluster ID | spark.databricks.service.clusterId | DATABRICKS\_CLUSTER\_ID |
     | Org ID | spark.databricks.service.orgId | DATABRICKS\_ORG\_ID |
     | Port | spark.databricks.service.port | DATABRICKS\_PORT |
3. With your virtual environment still activated, test connectivity to Azure Databricks as follows.

   ```bash
   databricks-connect test
   ```

   If the cluster you configured is not running, the test starts the cluster which will remain running until its configured autotermination time. The output should look similar to the following:

   ```
   * PySpark is installed at /.../.../pyspark
   * Checking java version
   java version "1.8..."
   Java(TM) SE Runtime Environment (build 1.8...)
   Java HotSpot(TM) 64-Bit Server VM (build 25..., mixed mode)
   * Testing scala command
   ../../.. ..:..:.. WARN NativeCodeLoader: Unable to load native-hadoop library for your platform... using builtin-java classes where applicable
   Using Spark's default log4j profile: org/apache/spark/log4j-defaults.properties
   Setting default log level to "WARN".
   To adjust logging level use sc.setLogLevel(newLevel). For SparkR, use setLogLevel(newLevel).
   ../../.. ..:..:.. WARN MetricsSystem: Using default name SparkStatusTracker for source because neither spark.metrics.namespace nor spark.app.id is set.
   ../../.. ..:..:.. WARN SparkServiceRPCClient: Now tracking server state for 5ab..., invalidating prev state
   ../../.. ..:..:.. WARN SparkServiceRPCClient: Syncing 129 files (176036 bytes) took 3003 ms
   Welcome to
         ____              __
        / __/__  ___ _____/ /__
       _\ \/ _ \/ _ `/ __/  '_/
      /___/ .__/\_,_/_/ /_/\_\   version 2...
         /_/

   Using Scala version 2.... (Java HotSpot(TM) 64-Bit Server VM, Java 1.8...)
   Type in expressions to have them evaluated.
   Type :help for more information.

   scala> spark.range(100).reduce(_ + _)
   Spark context Web UI available at https://...
   Spark context available as 'sc' (master = local[*], app id = local-...).
   Spark session available as 'spark'.
   View job details at <databricks-url>/?o=0#/setting/clusters/<cluster-id>/sparkUi
   View job details at <databricks-url>?o=0#/setting/clusters/<cluster-id>/sparkUi
   res0: Long = 4950

   scala> :quit

   * Testing python command
   ../../.. ..:..:.. WARN NativeCodeLoader: Unable to load native-hadoop library for your platform... using builtin-java classes where applicable
   Using Spark's default log4j profile: org/apache/spark/log4j-defaults.properties
   Setting default log level to "WARN".
   To adjust logging level use sc.setLogLevel(newLevel). For SparkR, use setLogLevel(newLevel).
   ../../.. ..:..:.. WARN MetricsSystem: Using default name SparkStatusTracker for source because neither spark.metrics.namespace nor spark.app.id is set.
   ../../.. ..:..:.. WARN SparkServiceRPCClient: Now tracking server state for 5ab.., invalidating prev state
   View job details at <databricks-url>/?o=0#/setting/clusters/<cluster-id>/sparkUi
   ```
4. If no connection-related errors are shown (`WARN` messages are okay), then you have successfully connected.
