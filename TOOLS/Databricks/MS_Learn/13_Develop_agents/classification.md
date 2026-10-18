---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/classification"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/classification"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classification

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/classification)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to classify a large volume of documents into predefined categories using Classification.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/classification](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/classification); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use Classification to classify your documents into predefined categories with AI.

Examples of classification include:

- Classifying customer call transcripts by intent
- Classifying documents by content type
- Classifying product reviews by sentiment

Classification is available through the [Agent Bricks UI](#ui), in [SQL](#sql), and with the [REST API](#rest-api).

## Create a classification agent in the UI

### Requirements

- A workspace that includes the following:
  - Serverless compute enabled. See [Serverless compute requirements](<../18_Compute/serverless.md#requirements>).
  - Unity Catalog enabled. See [Enable a workspace for Unity Catalog](<../27_Unity_Catalog/enable_workspaces.md>).
  - Access to a [serverless usage policy](<../25_Administration/budget_policies.md>) with a nonzero budget.
- This function is only available in some regions, see [AI function availability](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#ai-functions-azure).
- For workspaces with the [Enhanced Security and Compliance add-on](<../26_Security_compliance/enhanced_security_compliance/_index.md>),
  - See regional support for `ai_classify` for the appropriate [compliance standard](<../26_Security_compliance/security_profile.md>).
  - See [Manage Azure Databricks previews](<../25_Administration/manage_previews.md>) for how to enable it on your workspace.
- Ability to use the [`ai_classify` SQL function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_classify).
- Unstructured data that you want to classify. The data must be in a Unity Catalog volume or table.
  - To build your agent, you need at least 1 unlabeled document in your Unity Catalog volume or 1 row in your table.

Go to ![Agents icon.](<../_media/usersparkleicon_196f77_22ed8d.svg>) **Agents** in the left navigation pane of your workspace. Click **Create Agent**, and select **Text Classification**.

### Step 1. Select your source data

Use Classification to classify your documents.

1. Select your source data. You can select a volume with documents or a table with text data.
2. Click **Create Agent**.

### Step 2. Configure classification labels

After Classification processes your data, configure and refine your classification labels.

To add classification labels manually:

1. Click **+ Add label** to add a classification label.
2. Enter the label name and optional description, then click **Add label**.
3. Repeat 1-2 for each label you want to add.
4. (Optional) Enable **Multiple labels** if you want the agent to return more than one label.

To import labels from a table:

1. Click **Import from table**.
2. Select the table and click **Next**.
3. Select the label column, description column, and SQL warehouse.
4. Click **Preview** to see the labels that are imported.
5. If you're happy with the labels, click **Import and replace labels**.

You must have at least two labels defined to run classification. After you've finished adding your labels, click **Save and run classification**.

To configure additional options, click the options toggle ![Sliders icon.](<../_media/slidersicon_6a6c6b_48efa1.svg>) next to **Save and run classification**, then enable one or more of the following options:

- **Confidence scores**: Shows confidence levels for predicted labels.
- **Rationales**: Shows justification for predicted labels.

Classification classifies up to 5 documents and rows and displays the results. You can add more as well.



### Step 3. Review and improve classification responses

Review the classification responses and give feedback to improve the agent.

1. Review the document and classification response:

   - If the response is correct, give it a thumbs up.
   - If the response is incorrect, give it a thumbs down. Help Classification fix the response by selecting the correct label. Click **Save**.
2. To improve the agent's responses, adjust the classification label descriptions.
3. Compare versions to optimize the agent's performance. Click **Versions**. Next to a previous version, click **Compare** to compare the classification label descriptions of a previous version with the current version. Click **Restore** to restore a previous version.

### Step 4. Use the classification agent

If you're happy with the responses, start using the agent for classification at scale.

Click **Use Agent** in the upper-right. You can choose either:

- **Run in SQL** to use the agent to classify your entire volume or table. This opens a SQL query that uses `ai_classify` using the classification labels you defined. For more information on using `ai_classify` in SQL queries, see [`ai_classify` function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_classify).
- **Create a Lakeflow pipeline** that runs on scheduled intervals to invoke your agent on new data. This creates a Lakeflow pipeline that updates a streaming table with your classified data. You can configure the pipeline's schedule so that it runs when new data arrives. For more information on Lakeflow pipelines, see [Spark Declarative Pipelines on Lakeflow](<../07_Data_Engineering/ldp.md>).

## Classify documents in SQL

Call [`ai_classify`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_classify) in SQL to classify documents at scale:

```sql
SELECT ai_classify(
  'My password is leaked.',
  '["urgent", "not_urgent"]',
  MAP('version', '2.1')
);
```

See the [`ai_classify`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_classify) SQL reference.

## Classify documents with the REST API

Use the REST API to classify documents from applications, services, and automation workflows. See the [REST API docs](https://docs.databricks.com/api/ai-functions/v1/ai-classify) for reference.

The default rate limit for `ai_classify` REST API requests is 1,200 requests per minute per workspace. Contact your Databricks account team to request a higher limit.

The following example classifies a customer support message:

```bash
curl -X POST "$DATABRICKS_HOST/api/2.0/ai-functions/ai-classify" \
     -H "Authorization: Bearer $DATABRICKS_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{
  "content": "My password is leaked.",
  "labels": ["urgent", "not_urgent"],
  "options": {
    "instructions": "Classify the support request by urgency."
  }
}'
```

## Limitations

See [Limitations](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_classify#limitations)
