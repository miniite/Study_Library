---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/set_up"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/set-up"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up OpenSharing for your account (for providers)

**Learn page** · `install-set-up-deploy` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/opensharing/set-up)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to set up OpenSharing in your Azure Databricks account to enable you to share data securely with other organizations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/set-up](https://learn.microsoft.com/en-us/azure/databricks/opensharing/set-up); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to setup OpenSharing on Azure Databricks for data providers (organizations that want to use OpenSharing to share data securely).

If you are a *data recipient* (an organization that receives data that is shared using OpenSharing), see [Read data shared using Databricks-to-Databricks OpenSharing (for recipients)](<read_data_databricks/_index.md>).

Important

OpenSharing requires a Unity Catalog-enabled workspace. You can create one Unity Catalog-enabled workspace for share management. In some accounts, new workspaces are enabled for Unity Catalog automatically. See [Get started with Unity Catalog](<../27_Unity_Catalog/get_started.md>).

If creating a new Unity Catalog-enabled workspace is not an option, you can use the [open-source OpenSharing project](https://opensharing.io) to deploy your own OpenSharing server to share Delta tables from any platform.

Initial provider setup includes the following steps:

1. Enable OpenSharing on a Unity Catalog metastore.
2. (Optional) Install the Unity Catalog CLI.
3. Grant privileges to create and manager shares and recipients.
4. Configure time-to-live (TTL) of data materialization.
5. Configure storage network access.

## Requirements

As a data provider who is setting up your Azure Databricks account to be able to share data, you must have:

- At least one Azure Databricks workspace that is [enabled for Unity Catalog](<../27_Unity_Catalog/get_started.md>).

  You do not need to migrate all of your workspaces to Unity Catalog to take advantage of Databricks support for OpenSharing providers. See [Do I need Unity Catalog to use OpenSharing?](<opensharing/_index.md>).

  Recipients do not need to have a Unity Catalog-enabled workspace.
- Account admin role to enable OpenSharing for your Unity Catalog metastore.
- Metastore admin role or the `CREATE SHARE` and `CREATE RECIPIENT` privileges. See [Metastore admins](<../27_Unity_Catalog/admin_privileges/04_Metastore_admins.md#metastore-admins>).

  Note

  If your workspace was enabled for Unity Catalog automatically, you might not have a metastore admin. However, workspace admins in such workspaces have the `CREATE SHARE` and `CREATE RECIPIENT` privileges on the metastore by default.

  For more information, see [Get started with Unity Catalog](<../27_Unity_Catalog/get_started.md>) and [Workspace admin privileges when workspaces are enabled for Unity Catalog automatically](<../27_Unity_Catalog/admin_privileges/_index.md>).
- A cloud storage configuration that allows network access from the recipient.

## Enable OpenSharing on a metastore

You do not need to enable OpenSharing on your metastore if you intend to use OpenSharing only to share data with users on other Unity Catalog metastores in your account. Metastore-to-metastore sharing within a single Azure Databricks account is enabled by default.

Otherwise, follow these steps for each Unity Catalog metastore that manages data that you plan to share using OpenSharing.

1. As an Azure Databricks account admin, log in to the [account console](https://accounts.azuredatabricks.net).
2. In the sidebar, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
3. Click the name of a metastore to open its details.
4. Click the checkbox next to **Allow OpenSharing with parties outside your organization**.
5. Configure the recipient token lifetime.

   This configuration sets the period of time after which all recipient tokens expire and must be regenerated. Recipient tokens are used only in the [Databricks-to-Open sharing](<opensharing/_index.md>) protocol. Tokens are valid for a maximum of one year after creation.

   Note

   The recipient token lifetime for existing recipients is not updated automatically when you change the default recipient token lifetime for a metastore. In order to apply a new token lifetime to a given recipient, you must rotate their token. See [Manage recipient tokens](<create_recipient_token/_index.md>).

   To set the default recipient token lifetime:

   1. Confirm that **Set expiration** is enabled (this is the default).
   2. Enter a number of seconds, minutes, hours, or days, and select the unit of measure. Tokens are valid for a maximum of one year after creation.
   3. Click **Enable**.

   For more information, see [Security considerations for tokens](<create_recipient_token/_index.md>).
6. When sharing with a Azure Databricks recipient who is not in your account, enter an **Organization name**.

   Note

   Specifying a readable organization name helps recipients to identify their share providers and the corresponding provider objects in the recipient's provider list.
7. Click **Enable**.

## (Optional) Install the Unity Catalog CLI

To manage shares and recipients, you can use Catalog Explorer, SQL commands, or the Unity Catalog CLI. The CLI runs in your local environment and does not require Azure Databricks compute resources.

To install the CLI, see [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/).

## Grant permission to create and manage shares and recipients

Metastore admins have the ability to create and manage shares and recipients, including the granting of shares to recipients. Many provider tasks can be delegated by a metastore admin using the following privileges:

- `CREATE SHARE` on the metastore grants the ability to create shares.
- `CREATE RECIPIENT` on the metastore grants the ability to create recipients.
- `USE RECIPIENT` on grants the ability to list and view details for all recipients in the metastore.
- `USE SHARE` on the metastore grants the ability to list and view details for all shares in the metastore.
- `USE RECIPIENT`, `USE SHARE,` and `SET SHARE PERMISSION` combined give a user the ability to grant share access to recipients.
- The metastore admin has the ability to transfer ownership of any share.
- Share and recipient owners can update those objects and grant shares to recipients. Object creators are granted ownership by default, but ownership can be transferred.
- Share owners can add tables and volumes to shares, as long as they have `SELECT` access to the tables and `READ VOLUME` access to the volumes.

For details, see [Unity Catalog privileges reference](<../27_Unity_Catalog/privileges_reference/_index.md>) and the permissions listed for the OpenSharing tasks described.

## Configure TTL of data materialization

As a Azure Databricks account or metastore admin, you can configure the TTL of data materialization, which determines how long a materialized result is cached. Materializations occur when a recipient queries shared dynamic views, materialized views, streaming tables, and foreign tables. By default, the TTL is eight hours. The cache itself will be evicted by materialization after an additional three hours, providing extra time for existing queries to finish.

To change this value, do the following:

1. In your Azure Databricks workspace, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog** to open Catalog Explorer.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared with me** tab, click your organization name in the upper-right corner.
4. Click the top right ![Gear icon.](<../_media/gearicon_a97e6e_71c917.svg>) gear icon.
5. For **Materialization TTL**, enter your desired TTL value.

## Allow network access to storage

If your underlying cloud storage is configured with access controls, add your recipient's network to the allowlist so they can read shared tables.

Tip

Instead of manually configuring networking and firewall rules for each recipient, use [SecureConnect](<secureconnect_provider/_index.md>) to broker access through a managed proxy.

For details, see [Configure Azure Storage firewalls and virtual networks](https://learn.microsoft.com/en-us/azure/storage/common/storage-network-security?tabs=azure-portal) and [Configure a firewall for serverless compute access](<../26_Security_compliance/serverless_firewall_config/_index.md>).

## Next steps

- Create [a share](<create_share/_index.md>)
- Share [data using Databricks-to-Databricks sharing](<share_data_databricks.md>)
- Share [data using the Databricks-to-Open sharing protocol](<share_data_open.md>)
- Audit [Audit and monitor data sharing](<audit_logs.md>)
