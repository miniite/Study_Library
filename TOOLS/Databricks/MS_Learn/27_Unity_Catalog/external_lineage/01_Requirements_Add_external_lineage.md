---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/external_lineage/01_Requirements_Add_external_lineage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/external-lineage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# External lineage - Requirements + Add external lineage metadata

[← overview](<_index.md>) · [Model external lineage relationships →](<02_Model_external_lineage_relationshi.md>) · section 1/2 of [External lineage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Learn how to add external lineage metadata to Unity Catalog so that workloads that run outside of Azure Databricks are captured in Unity Catalog data lineage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/external-lineage](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/external-lineage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

To add external lineage metadata in Unity Catalog, you must have the following privileges, depending on the specific task:

- To create an external metadata securable object in Unity Catalog, you must have the `CREATE EXTERNAL METADATA` privilege on the metastore.
- To specify lineage relationships between an external metadata object and any other Unity Catalog object, you must have the `MODIFY` privilege on the external metadata object.
- To specify a downstream lineage relationship to a Unity Catalog object, you must have read privileges on the object (for example, `SELECT` on a table).
- To specify an upstream lineage relationship to a Unity Catalog object, you must have write privileges on the object (for example, `MODIFY` on a table).

To add external lineage metadata:

1. Create an external metadata securable object in Unity Catalog.

   This object represents an entity in an external system, such as a dashboard in Tableau.
2. Configure a lineage relationship between the external metadata object and another Unity Catalog object, such as a table, model, path, or other external metadata object.

   When you have created lineage relationships, the external metadata object appears in the lineage graph view.

You can create external metadata objects and configure lineage relationships using the Catalog Explorer UI. To start from an existing lineage graph, click **Create external lineage** in the upper-right corner of the graph. You can also begin from the **External data** section in Catalog Explorer, as described in the following sections.

### Create an external metadata object

You can create an external metadata object using Catalog Explorer, the [External Metadata API](https://docs.databricks.com/api/workspace/externalmetadata), or the [Databricks SDK for Python](<../../23_Developers/sdk_python/_index.md>).

To use Catalog Explorer to create an external metadata object:

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click the **External data >** button, go to the **External Metadata** tab, and click **Create external metadata**.
3. Specify the metadata details.

   Required:

   - **Name**: Enter a human-readable name that helps Azure Databricks users understand what they are seeing in lineage. External metadata objects are Unity Catalog [securable objects](<../permissions_concepts/01_Securable_objects.md#securable-objects>), so the name must follow Unity Catalog object naming rules. See  [Securable object naming requirements](<../requirements.md#naming-requirements>).
   - **System type**: Select from the list of common external data and BI systems. If you don't find yours, select **Custom**.
   - **Entity type**: Enter the type of object, such as "table" or "dashboard."

   Optional:

   - **URL**: Enter the URL of the object if you want lineage graph viewers to be able to click through to the external asset (such as a Tableau dashboard, for example).
   - **Description**

   Advanced:

   - **Columns**: If you want to do column-level mapping from this external object to another Unity Catalog object, enter column names. Select **UI** to enter them one at a time or **Text Input** to enter a comma-delimited list in a single text box.
   - **Properties**: If there are other properties that you want to track in lineage, enter them as a JSON key-value pairs. You can use the **UI** to enter each key-value pair, or enter a complete **JSON** object.
4. Click **Create**.

   A dialog gives you the option to view the external metadata object or to create lineage relationships for the object.

To create an external metadata object programmatically, use the Databricks SDK for Python or the REST API. The following examples create an external metadata object that represents a Salesforce table.

#### Python SDK

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.catalog import ExternalMetadata, SystemType

w = WorkspaceClient()

external_metadata = w.external_metadata.create_external_metadata(
    external_metadata=ExternalMetadata(
        name="salesforce_accounts",
        system_type=SystemType.SALESFORCE,
        entity_type="table",
        url="https://my-org.salesforce.com/lightning/o/Account/list",
        description="Salesforce Account records ingested into Databricks.",
    )
)
```

For the full list of parameters, see the [External Metadata API](https://docs.databricks.com/api/workspace/externalmetadata).

#### REST API

Replace `<workspace-url>` with your workspace URL. This example assumes the `DATABRICKS_TOKEN` environment variable is set to a Databricks personal access token.

```bash
curl -X POST \
  https://<workspace-url>/api/2.0/lineage-tracking/external-metadata \
  -H "Authorization: Bearer $DATABRICKS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "salesforce_accounts",
    "system_type": "SALESFORCE",
    "entity_type": "table",
    "url": "https://my-org.salesforce.com/lightning/o/Account/list",
    "description": "Salesforce Account records ingested into Databricks."
  }'
```

For the full list of request fields, see the [External Metadata API](https://docs.databricks.com/api/workspace/externalmetadata).

### Create lineage relationships

You can create lineage relationships using Catalog Explorer, the [External Lineage API](https://docs.databricks.com/api/workspace/externallineage/createexternallineagerelationship), or the [Databricks SDK for Python](<../../23_Developers/sdk_python/_index.md>).

To add relationships between an external metadata object and other Unity Catalog objects:

1. Follow the prompt mentioned above or find the existing external metadata object in Catalog Explorer:

   1. Click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**
   2. Click the **External data >** button
   3. Go to the **External Metadata** tab and select the external metadata object.
2. Click **Create lineage relationship**.
3. Select whether you want to create an upstream or downstream relationship.
4. Enter the **Object type** that you want to create the relationship to:

   - **Table**: Select the table using the search dialog.
   - **Model**: Select the model using the search dialog, and then select the model version.
   - **Path**: For volumes or external locations, enter the path.
   - **External metadata**: Select the external metadata object from the drop-down menu.
5. (Optional) Click **Advanced** to add:

   - Column mappings between the external metadata object and the source or target object.
   - Other metadata as JSON key-value pairs. For example, you can use these to enter the text of the query that created a table from the external metadata object or annotations that explain the external workflow that generated the relationship.
6. Click **Create**.

You can now see the external lineage relationship in the Lineage tab of the related objects.

To create a lineage relationship programmatically, use the Databricks SDK for Python or the REST API. Specify the `source` and `target` objects, where each object is a Unity Catalog table, path, model version, or external metadata object. The following examples create a relationship from a Unity Catalog table to the `salesforce_accounts` external metadata object, mapping the table's `id` column to the external object's `external_id` column.

#### Python SDK

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.catalog import (
    CreateRequestExternalLineage,
    ExternalLineageObject,
    ExternalLineageTable,
    ExternalLineageExternalMetadata,
    ColumnRelationship,
)

w = WorkspaceClient()

relationship = w.external_lineage.create_external_lineage_relationship(
    external_lineage_relationship=CreateRequestExternalLineage(
        source=ExternalLineageObject(
            table=ExternalLineageTable(name="main.sales.accounts")
        ),
        target=ExternalLineageObject(
            external_metadata=ExternalLineageExternalMetadata(
                name="salesforce_accounts"
            )
        ),
        columns=[ColumnRelationship(source="id", target="external_id")],
    )
)
```

For the full list of parameters, see the [External Lineage API](https://docs.databricks.com/api/workspace/externallineage/createexternallineagerelationship).

#### REST API

Replace `<workspace-url>` with your workspace URL. This example assumes the `DATABRICKS_TOKEN` environment variable is set to a Databricks personal access token.

```bash
curl -X POST \
  https://<workspace-url>/api/2.0/lineage-tracking/external-lineage \
  -H "Authorization: Bearer $DATABRICKS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "source": { "table": { "name": "main.sales.accounts" } },
    "target": { "external_metadata": { "name": "salesforce_accounts" } },
    "columns": [{ "source": "id", "target": "external_id" }]
  }'
```

For the full list of request fields, see the [External Lineage API](https://docs.databricks.com/api/workspace/externallineage/createexternallineagerelationship).
