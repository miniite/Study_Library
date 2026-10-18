---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/budget_policies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/budget-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI Search usage policies

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-search/budget-policies)

<!-- explainer:start -->
> **From Microsoft Learn** - Apply usage policies to Databricks AI Search endpoints and indexes to group, filter, and track serverless spending in a dedicated billing UI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/budget-policies](https://learn.microsoft.com/en-us/azure/databricks/ai-search/budget-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

You can apply a usage policy to an AI Search endpoint or index to track its serverless spending by team or project.

Usage policies enable administrators to group and filter billing records across all Azure Databricks serverless products, and provide a dedicated UI for tracking spending. Usage policies are created by workspace admins and can be applied to AI Search endpoints and indexes. For general information and details about how to create and manage usage policies, see [Attribute usage with serverless usage policies](<../25_Administration/budget_policies.md>).

For general information on how to manage your costs when using AI Search, see [AI Search cost management guide](<cost_management.md>).

## Apply a usage policy to an endpoint

You can apply a usage policy when you create an endpoint, or you can edit the endpoint later to apply a policy.

### Apply usage policy at endpoint creation

#### Databricks UI

Follow these steps to create an AI Search endpoint and apply a usage policy:

1. In the left sidebar, click **Compute**.
2. Click the **AI Search** tab and click **Create**.
3. Click the arrow to the right of **Advanced Settings** to open that section of the dialog.

   ![Create AI Search endpoint dialog.](<../_media/vector_search_create_endpoint_514925_125102.png>)
4. Select a policy from the **Usage Policy** dropdown menu.
5. Click **Confirm**.

#### Python SDK

```python
client.create_endpoint(
   name="vector_search_endpoint_name",
   endpoint_type="STANDARD",
   budget_policy_id="12345678-1234-1234-1234-1234567890ab",
)

client.update_endpoint_budget_policy(
   name="vector_search_endpoint_name",
   budget_policy_id="12345678-1234-1234-1234-1234567890ab",
)
```

#### REST API

```json
{
  "budget_policy_id": "12345678-1234-1234-1234-1234567890ab"
}
```

### Edit a usage policy for an endpoint

To edit a usage policy for an endpoint using the Databricks UI:

1. On the endpoint page, click the pencil icon.

   ![Pencil icon to edit usage policies on endpoint page.](<../_media/edit_budget_policy_616309_81df26.png>)
2. Select a policy from the dropdown menu and click **Save**.

To edit a policy using the Python SDK or the REST API, see the tabs under  [Apply usage policy at endpoint creation](#create).

## Apply a usage policy to an index

You can apply a usage policy when you create an index, or you can edit the index later to apply a policy.

### Apply usage policy at index creation

#### Databricks UI

When creating an AI Search index in the Databricks UI, you can select a usage policy from the **Usage Policy** dropdown under **Advanced settings** in the index creation dialog. See [Create index using the UI](<create_ai_search/_index.md>).

#### Python SDK

```python
from databricks.ai_search.client import AISearchClient

client = AISearchClient()

client.create_delta_sync_index(
    endpoint_name="vector_search_endpoint_name",
    index_name="index_name",
    source_table_name="catalog.schema.table",
    primary_key="id",
    pipeline_type="TRIGGERED",
    budget_policy_id="12345678-1234-1234-1234-1234567890ab",
)
```

#### REST API

```json
{
  "name": "index_name",
  "endpoint_name": "vector_search_endpoint_name",
  "primary_key": "id",
  "index_type": "DELTA_SYNC",
  "delta_sync_index_spec": {
    "source_table": "catalog.schema.table",
    "pipeline_type": "TRIGGERED",
    "budget_policy_id": "12345678-1234-1234-1234-1234567890ab"
  }
}
```

### Edit a usage policy for an index

To edit a usage policy for an index using the Python SDK:

```python
client.update_index_budget_policy(
    index_name="index_name",
    budget_policy_id="12345678-1234-1234-1234-1234567890ab",
)
```

## Query spending by usage policy

To query spending by usage policy, you must have the usage policy ID. To get the usage policy ID using the UI, follow these steps as an admin user:

1. Click your username in the top bar of the Databricks workspace and click **Settings**.
2. Click **Compute**.
3. Next to **Serverless usage policies**, click **Manage**.
4. Select a serverless usage policy. The usage policy ID appears in the upper-right section, **About this policy**.

To get the usage policy ID using the REST API, see [List policies](https://docs.databricks.com/api/account/budgetpolicy/list).

The following query aggregates spending by the usage policy ID. Replace `<INSERT USAGE POLICY ID>` with the usage policy ID.

```sql
WITH vector_search_usage_by_budget_policy (
 SELECT *,
        CASE WHEN usage_type = "STORAGE_SPACE" THEN 'storage'
             ELSE 'serving'
       END as workload_type
   FROM system.billing.usage
  WHERE billing_origin_product = 'VECTOR_SEARCH'
  AND usage_metadata.endpoint_name IS NOT NULL
  AND usage_metadata.budget_policy_id = '<INSERT USAGE POLICY ID>'
),
daily_usage_by_budget_policy AS (
 SELECT workspace_id,
      cloud,
      usage_date,
      workload_type,
      usage_metadata.endpoint_name as vector_search_endpoint,
      CASE WHEN workload_type = 'serving' THEN SUM(usage_quantity)
           ELSE null
           END as dbus,
      CASE WHEN workload_type = 'storage' THEN SUM(usage_quantity)
           ELSE null
           END as dsus
FROM vector_search_usage_by_budget_policy
GROUP BY all
ORDER BY 1,2,3,4,5,6 DESC
)
SELECT * FROM daily_usage_by_budget_policy
```

## Limitations

For AI Search, usage policies have the following limitations:

- Usage policies do not enforce spending limits for AI Search.
