---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/admin/prerequisites"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakewatch prerequisites

**Learn page** · `install-set-up-deploy` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/admin/prerequisites)

<!-- explainer:start -->
> **From Microsoft Learn** - This page walks you through the features you must enable in the workspace you plan to use with Lakewatch.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/admin/prerequisites](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/admin/prerequisites); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Lakewatch is in [Private Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To request access, reach out to your Azure Databricks account team.

This page walks you through the features you must enable in the workspace you plan to use with Lakewatch.

## Unity Catalog

Unity Catalog must be enabled in your Lakewatch workspace. All of the tables that Lakewatch creates go into the Unity Catalog that you configure during the installation process, and this catalog cannot be using the legacy hive metastore.

## Serverless SQL warehouse

When interacting with the Lakewatch user interface, a SQL warehouse is used to provide the data seen in the UI.

Some of the reporting features of Lakewatch also use the Serverless SQL warehouse for background tasks. The installation wizard automatically creates a small SQL warehouse for use with Lakewatch so that you have separate cost attribution and control.

## Serverless job compute

The jobs that Lakewatch creates use serverless job compute for lower latency and more predictable performance as your data scales up. Classic compute isn't supported.

Accounts created after December 16, 2024 (AWS and Azure) or February 3, 2026 (GCP) have serverless compute auto-enabled. Older accounts require an **account admin** to manually enable it in the Accounts Console.

To enable serverless compute at the account level:

1. Log in to the **Accounts Console** as an **account admin**.
2. Go to **Settings** > **Feature enablement**.
3. Find **Serverless compute** and enable it.
4. If prompted (AWS and GCP only), accept the serverless terms of service.
5. Wait 1–2 minutes for the setting to propagate, then refresh the Lakewatch onboarding page.

Warning

The **Serverless compute** setting in the workspace-level **Feature Previews** page is unrelated. That setting controls access management and rate limits, not serverless eligibility. The account-level setting in the Accounts Console is the one required for Lakewatch.
