---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/prophecy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/prep/prophecy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to Prophecy

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/prep/prophecy)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to set up Azure Databricks to integrate with Prophecy.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/prep/prophecy](https://learn.microsoft.com/en-us/azure/databricks/partners/prep/prophecy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Prophecy helps teams be successful and productive on Apache Spark and Apache Airflow with low-code development, scheduling, and metadata.

You can integrate your Azure Databricks compute resources with Prophecy.

For a general overview and demonstration of Prophecy, watch the following YouTube video (26 minutes).

## Connect to Prophecy using Partner Connect

For an overview of the Partner Connect procedure, watch this YouTube video (3 minutes).

### Steps to connect

1. [Connect to data prep partners using Partner Connect](<prep.md>).
2. In your Prophecy account, on the navigation bar, click **Metadata**.
3. Click **Fabrics**. The fabric for your workspace should be displayed.
4. Do one of the following:
   - If the fabric is displayed, skip ahead to next steps.
   - If the fabric is not displayed, you can troubleshoot by connecting manually.

## Connect to Prophecy manually

Use the steps in this section to connect Prophecy to your workspace.

Note

To connect to Prophecy faster, use Partner Connect.

### Requirements

To complete this series of steps, you need a an Azure Databricks [personal access token](https://docs.databricks.com/api/workspace/tokenmanagement) or a [Microsoft Entra ID (formerly Azure Active Directory) token](<../23_Developers/auth.md>).

Note

As a security best practice, when you authenticate with automated tools, systems, scripts, and apps, Databricks recommends that you use personal access tokens belonging to [service principals](<../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../25_Administration/manage_service_principals/_index.md>).

### Steps to connect manually

To connect to Prophecy manually, do the following:

1. Sign in to your Prophecy account, or create a new Prophecy account, at <https://app.prophecy.io>.
2. On the navigation bar, click **Metadata**.
3. Click the **Fabrics** tab.

   Important

   If you sign in to your organization's Prophecy account, there may already be a list of existing fabric entries. *These entries might contain connection details for workspaces that are separate from yours.* If you want to reuse one of these fabrics, and you trust the workspace and have access to it, then skip the following steps.
4. Click the plus (**+**) icon.
5. Click the **Fabric** tab.
6. Enter a **Name**, select a **Team**, and enter an optional **Description**. (Do not change the **Execution Url** value.)
7. Click **Create Fabric**.
8. In the list of fabrics, click the name of the fabric that you just added.

[Learn about Fabric usage patterns](https://docs.prophecy.io/concepts/fabrics).

## Next steps

- See [Creating a Pipeline](https://docs.prophecy.io/concepts/project/pipeline/#creating-a-pipeline) in the Prophecy documentation.

## Additional resources

[Prophecy website](https://prophecy.io)
