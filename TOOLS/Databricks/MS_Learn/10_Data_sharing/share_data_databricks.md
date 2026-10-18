---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/share_data_databricks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/share-data-databricks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is the OpenSharing Databricks-to-Databricks protocol?

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/opensharing/share-data-databricks)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to share data securely with any Databricks user, regardless of account or cloud host, using Databricks-to-Databricks OpenSharing and Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/share-data-databricks](https://learn.microsoft.com/en-us/azure/databricks/opensharing/share-data-databricks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page gives an overview of how to use Databricks-to-Databricks OpenSharing to share data securely with any Databricks user, regardless of account or cloud host, as long as that user has access to a workspace enabled for [Unity Catalog](<../27_Unity_Catalog/unity_catalog.md>).

## Who should use Databricks-to-Databricks OpenSharing?

There are three ways to share data using OpenSharing.

1. **The Databricks-to-Databricks sharing protocol**, covered in this article, lets you share data from your Unity Catalog-enabled workspace with users who also have access to a Unity Catalog-enabled Databricks workspace.

   This approach uses the OpenSharing server that is built into Azure Databricks and provides support for notebook sharing, Unity Catalog data governance, auditing, and usage tracking for both providers and recipients. The integration with Unity Catalog simplifies setup and governance for both providers and recipients and improves performance.
2. **The Databricks-to-Open sharing protocol** lets you share data that you manage in a Unity Catalog-enabled Databricks workspace with users on any computing platform.

   See [What is the Databricks-to-Open sharing protocol?](<share_data_open.md>).
3. **A customer-managed implementation of the open-source OpenSharing server** lets you share from any platform to any platform, whether Databricks or not.

   See [the open source project](https://go.delta.io/sharing).

For an introduction to OpenSharing and more information about these three approaches, see [What is OpenSharing?](<opensharing/_index.md>).

## Databricks-to-Databricks OpenSharing workflow

This section provides a high-level overview of the Databricks-to-Databricks sharing workflow, with links to detailed documentation for each step.

In the Databricks-to-Databricks OpenSharing model:

1. The data provider creates a *share* in the provider's Unity Catalog metastore. This named object contains a collection of tables, views, volumes, and notebooks registered in the metastore.

   For details, see [Create shares for OpenSharing](<create_share/_index.md>).
2. The data provider creates a *recipient* object in the provider's Unity Catalog metastore, representing the user or group of users who access the data included in the share. The provider can either invite the recipient by [email](<opensharing/_index.md>) or identify them with the *sharing identifier* of the Unity Catalog metastore attached to the workspace the recipient uses to access the share.

   For details, see [Create a recipient object for Azure Databricks users](<create_recipient.md#create-recipient-db-to-db>).
3. The data provider grants the recipient access to the share.

   For details, see [Manage access to OpenSharing data shares (for providers)](<grant_access.md>).
4. The share becomes available in the recipient's Databricks workspace, and recipients can access it using Catalog Explorer, the Databricks CLI, or SQL commands in an Azure Databricks notebook or the Databricks SQL query editor.

   To access the tables, views, volumes, and notebooks in a share, a metastore admin or [privileged user](<read_data_databricks/_index.md>) must create a catalog from the share. Then that user or another user who is granted the appropriate privilege can give other users access to the catalog and objects in the catalog. Granting permissions on shared catalogs and data assets works just like it does with any other assets registered in Unity Catalog, with the important distinction being that users can be granted only read access on objects in catalogs that are created from OpenSharing shares.

   Shared notebooks live at the catalog level, and any user with the `USE CATALOG` privilege on the catalog can access them.

   For details, see [Read data shared using Databricks-to-Databricks OpenSharing (for recipients)](<read_data_databricks/_index.md>).

## Improve table read performance with history sharing

Databricks-to-Databricks table shares can improve performance by enabling history sharing. Sharing history improves performance by leveraging temporary security credentials from your cloud storage, scoped-down to the root directory of the provider's shared Delta table, resulting in performance that is comparable to direct access to source tables.

- For new table shares, specify `WITH HISTORY` when creating the table share. See [Add tables to a share](<create_share/_index.md>). When you share a table using compute on Databricks Runtime 16.2 and above, `WITH HISTORY` is the default.
- For existing table shares, you must alter the share to share table history. See [Update shares](<manage_share/_index.md>). When you share a table using compute on Databricks Runtime 16.2 and above, `WITH HISTORY` is the default.

When you share an entire schema, all tables in the schema are shared with history by default.

Note

Tables with partitioning enabled do not receive the performance benefits of history sharing. See [Specify table partitions to share](<create_share/_index.md>)

When you share a streaming table, `WITH HISTORY` has no effect. Catalog Explorer shows a blank history value for the streaming table, and the sharing API returns `history_data_sharing_status` as `DISABLED`. This is expected and doesn't indicate a misconfiguration. Recipients read the streaming table through serverless compute, which accesses the underlying history it needs. See [Add streaming tables to a share](<create_share/_index.md>).

For cloud token eligibility requirements and data privacy considerations, see [Cloud token eligibility](<create_share/03_Add_tables_to_a_share.md#cloud-token-eligibility>).

## Databricks-to-Databricks OpenSharing support matrix for cloud environments

Databricks-to-Databricks OpenSharing supports sharing within the same environment type. Commercial clouds include workspaces with compliance controls enabled, such as FedRAMP Moderate. Sharing with Azure Government environments is not supported.

Important

Sharing across regulatory domains is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

In this matrix, each row represents the provider environment (the metastore sharing data), and each column represents the recipient environment (the metastore receiving shared data).

| **Provider** | Recipient: Commercial clouds | Recipient: AWS GovCloud | Recipient: AWS GovCloud DoD | Recipient: Azure China |
| --- | --- | --- | --- | --- |
| Commercial clouds | ✓ | ✓ | ✓ | ✓ |
| AWS GovCloud | ✓ | ✓ | ✓ |  |
| AWS GovCloud DoD | ✓ | ✓ | ✓ |  |
| Azure China | ✓ |  |  | ✓ |

### Limitations

The following limitations apply to cross-regulatory domain sharing:

- [Cloud tokens](<create_share/03_Add_tables_to_a_share.md#cloud-token-eligibility>) are used unless a share crosses into or out of AWS GovCloud or AWS GovCloud DoD. In these following cases, tables are shared using pre-signed URLs instead:
  - A commercial cloud shares to or receives shares from either AWS GovCloud or AWS GovCloud DoD.
  - AWS GovCloud and AWS GovCloud DoD share with each other.
