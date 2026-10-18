---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sqltools_driver/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sqltools-driver"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Driver for SQLTools for Visual Studio Code - Requirements

[← overview](<_index.md>) · [Connect to a schema →](<02_Connect_to_a_schema.md>) · section 1/4 of [Databricks Driver for SQLTools for Visual Studio Code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to use the Databricks Driver for SQLTools along with Visual Studio Code to explore SQL objects and to run SQL queries in remote Databricks SQL warehouses.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sqltools-driver](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sqltools-driver); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you can use the Databricks Driver for SQLTools, your Azure Databricks workspace and your local development machine must meet the following requirements.

- [Workspace requirements](#workspace-requirements)
- [Local development machine requirements](#local-development-machine-requirements)
- [Authentication](#authentication)
  - [Azure Databricks personal access token authentication](#azure-databricks-personal-access-token-authentication)
  - [Azure Databricks OAuth machine-to-machine (M2M) authentication](#azure-databricks-oauth-machine-to-machine-m2m-authentication)
  - [Azure Databricks OAuth user-to-machine (U2M) authentication](#azure-databricks-oauth-user-to-machine-u2m-authentication)
  - [Azure CLI authentication](#azure-cli-authentication)

### Workspace requirements

You must have at least one Azure Databricks workspace available, and the workspace must meet the following requirements:

- The workspace must contain at least one Databricks SQL [warehouse](<../../18_Compute/sql_warehouse.md>).

  Note

  Azure Databricks [clusters](<../../18_Compute/compute.md>) are not supported by the Databricks Driver for SQLTools.
- For workspaces that are enabled for [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>), the workspace must contain at least one catalog, with at least one schema (formally called a database) within that catalog.

  - [Explore database objects](<../../06_Data_guides/database_objects_e3b4c9/_index.md>).
  - [Create a catalog](<../../06_Data_guides/create_catalog/_index.md>).
  - [Create a schema](<../../06_Data_guides/create_schema.md>).
- For workspaces that are not enabled for Unity Catalog, the workspace must contain at least one schema (formerly called a database).

  - [Explore database objects](<../../06_Data_guides/database_objects_e3b4c9/_index.md>).
  - [Create a schema](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-schema).

### Local development machine requirements

You must have the following on your local development machine:

- Visual Studio Code version 1.70 or higher. To view your installed version, click **Code > About Visual Studio Code** from the manin menu on Linux or macOS and **Help > About** on Windows. To download, install, and configure Visual Studio Code, see [Setting up Visual Studio Code](https://code.visualstudio.com/docs/setup/setup-overview).
- The [SQLTools](https://marketplace.visualstudio.com/items?itemName=mtxr.sqltools) extension for Visual Studio Code.
- The [Databricks Driver for SQLTools](https://marketplace.visualstudio.com/items?itemName=databricks.sqltools-databricks-driver) extension for Visual Studio Code.

To install the SQLTools extension, go to [SQLTools](https://marketplace.visualstudio.com/items?itemName=mtxr.sqltools) and then click **Install**, or:

1. In Visual Studio Code, click **View > Extensions** on the main menu.
2. In the **Search Extensions in Marketplace** box, enter `SQLTools`.
3. Click the **SQLTools** entry from **Matheus Teixeira**.

   Note

   There might be multiple **SQLTools** entries listed. Be sure to click the entry from **Matheus Teixeira**.
4. Click **Install**.

To install the Databricks Driver for SQLTools extension, go to [Databricks Driver for SQLTools](https://marketplace.visualstudio.com/items?itemName=databricks.sqltools-databricks-driver) and then click **Install**, or:

1. In Visual Studio Code, click **View > Extensions** on the main menu.
2. In the **Search Extensions in Marketplace** box, enter `Databricks Driver for SQLTools`.
3. Click the **Databricks Driver for SQLTools** entry.
4. Click **Install**.

### Authentication

You must set up authentication for the Databricks Driver for SQLTools as follows.

The Databricks Driver for SQLTools supports the following Azure Databricks authentication types:

- [Azure Databricks personal access token authentication](#auth-pat)
- [Azure Databricks OAuth machine-to-machine (M2M) authentication](#auth-m2m)
- [Azure Databricks OAuth user-to-machine (U2M) authentication](#auth-u2m)
- [Azure CLI authentication](#auth-azure-cli)

Note

The Databricks Driver for SQLTools does not support Microsoft Entra ID tokens.

#### Azure Databricks personal access token authentication

To use the Databricks Driver for SQLTools with Azure Databricks [personal access token authentication](<../pat/_index.md>), you must have an Azure Databricks personal access token. To create a personal access token, follow the steps in [Create personal access tokens for workspace users](<../pat/_index.md>).

#### Azure Databricks OAuth machine-to-machine (M2M) authentication

You can use Azure Databricks [OAuth machine-to-machine (M2M) authentication](<../oauth_m2m/_index.md>) to authenticate with the Databricks Driver for SQLTools, as follows:

Note

Azure Databricks OAuth M2M authentication is available in Databricks Driver for SQLTools versions 0.4.2 and above.

1. Complete the configuration steps for OAuth M2M authentication. See [OAuth machine-to-machine (M2M) authentication](<../oauth_m2m/_index.md>).
2. Create an Azure Databricks configuration profile with your OAuth M2M authentication configuration settings. See the “Config” section of [OAuth machine-to-machine (M2M) authentication](<../oauth_m2m/_index.md>).
3. [Install and open the Databricks extension for Visual Studio Code](<../install.md>) on your local development machine.
4. In the Databricks IDE extension, click the **Configure** button in the **Configuration** pane. If the **Configure** button is not displayed, click the gear (**Configure workspace**) icon instead.
5. In the **Command Palette**, for **Databricks Host**, enter your Azure Databricks [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`, and then press **Enter**.
6. Select the configuration profile entry that matches the one that you created in step 2.
7. Complete the on-screen instructions in your web browser to finish authenticating with your Azure Databricks account.

#### Azure Databricks OAuth user-to-machine (U2M) authentication

You can use Azure Databricks [OAuth user-to-machine (U2M) authentication](<../oauth_u2m/_index.md>) to authenticate with the Databricks Driver for SQLTools, as follows:

Note

Azure Databricks OAuth U2M authentication is available in Databricks Driver for SQLTools versions 0.4.2 and above.

1. [Install and open the Databricks extension for Visual Studio Code](<../install.md>) on your local development machine.
2. In the Databricks IDE extension, click the **Configure** button in the **Configuration** pane. If the **Configure** button is not displayed, click the gear (**Configure workspace**) icon instead.
3. In the **Command Palette**, for **Databricks Host**, enter your Azure Databricks [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`. Then press **Enter**.
4. Select **OAuth (user to machine)**.
5. Complete the on-screen instructions in your web browser to finish authenticating with your Azure Databricks account. If prompted, allow `all-apis` access.

#### Azure CLI authentication

You can use the [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli#install) to authenticate with the Databricks Driver for SQLTools, as follows:

Note

Authenticating with the Azure CLI is in an [Experimental](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types) feature state. This feature is available in Databricks Driver for SQLTools versions 0.4.2 and above.

1. [Install the Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli#install) on your local development machine, if you have not done so already.
2. [Install and open the Databricks extension for Visual Studio Code](<../install.md>) on your local development machine.
3. In the Databricks IDE extension, click the **Configure** button in the **Configuration** pane. If the **Configure** button is not displayed, click the gear (**Configure workspace**) icon instead.
4. In the **Command Palette**, for **Databricks Host**, enter your Azure Databricks [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`. Then press **Enter**.
5. Select **Azure CLI**.
6. Follow the on-screen prompts to finish authenticating with the Azure CLI.
