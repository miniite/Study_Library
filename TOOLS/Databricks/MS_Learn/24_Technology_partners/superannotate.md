---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/superannotate"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/ml/superannotate"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to SuperAnnotate

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/ml/superannotate)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect your Azure Databricks workspace to SuperAnnotate. Build and evaluate top-performing models using high-quality training data all within a single, integrated enterprise platform.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/ml/superannotate](https://learn.microsoft.com/en-us/azure/databricks/partners/ml/superannotate); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

SuperAnnotate's Python [SDK](https://doc.superannotate.com/docs/python-sdk) integrates with Azure Databricks to provide an all-in-one AI data infrastructure platform that helps to annotate, debug, manage, and version top-quality training data with Azure Databricks' exhaustive data management, distributed computing, and machine learning capabilities.

The SuperAnnotate connector simplifies this process by transforming annotation data into Apache Spark dataframes, enabling ML teams to shift their focus from data wrangling to training their machine learning models. This collaboration includes the ability to set up active learning workflows, where low-confidence predictions are automatically routed to the SuperAnnotate platform.

## Requirements

Before you integrate with SuperAnnotate, you must have the following:

- A Databricks SQL [warehouse](<../18_Compute/create/_index.md>) in your Azure Databricks workspace.
- A Azure Databricks [personal access token](https://docs.databricks.com/api/workspace/tokenmanagement).

  Note

  As a security best practice, when you authenticate with automated tools, systems, scripts, and apps, Databricks recommends that you use personal access tokens belonging to [service principals](<../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../25_Administration/manage_service_principals/_index.md>).

## Connect to SuperAnnotate using Partner Connect

Note

Partner Connect only supports SQL warehouses for SuperAnnotate.

To connect your Azure Databricks workspace to SuperAnnotate using Partner Connect, do the following:

1. In the sidebar, click ![Marketplace icon](<../_media/marketplace_7a0066_c4e1d7.png>) **Marketplace**.
2. In **Partner Connect integrations**, click **View all**.
3. Click the partner tile.
4. Check the provided information, and click **Next**.

You will be redirected to SuperAnnotate, where you can sign up, or log in if you already have an account.

After these steps, an Organization will be created for you, along with your first team, named My Team. Your organization will also automatically have a Databricks integration with the values given in Step 3, and it will be added to the team by default.

## Next steps

Once you've set up your organization and team through Partner Connect, you'll need to [create](https://doc.superannotate.com/docs/create-a-project#create-a-project) an [LLMs and generative AI project](https://doc.superannotate.com/docs/getting-started-multimodal). Set up your form according to the data you'll be importing, and add [items with your Databricks](https://doc.superannotate.com/docs/integration-databricks#add-items-with-databricks-integration) integration.

## Additional resources

Explore the following SuperAnnotate resources:

- [Website](https://www.superannotate.com/)
- [Documentation](https://doc.superannotate.com/)
