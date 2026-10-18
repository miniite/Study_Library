---
id: "TOOLS/Databricks/MS_Learn/23_Developers/faqs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/faqs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Frequently asked questions about the Databricks IDE extension

**Learn page** · `faq` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/faqs)

<!-- explainer:start -->
> **From Microsoft Learn** - Read frequently asked questions about the Databricks extension for Visual Studio Code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/faqs](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/faqs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article lists frequently asked questions about the Databricks IDE extension. See [Databricks IDE extension](<vscode_ext.md>).

## What if I have the Databricks IDE extension installed already?

If you install a newer version of Databricks IDE extension, the extension makes a best effort to upgrade. You can always switch back to the pre-release version, or choose a specific version, as long as your Visual Studio Code version supports it. Extension version 2.20.0 and above requires Visual Studio Code version 1.104.0 or above. See [Install a different version of the extension](<install.md#another-version>).

## What happens if I have a Declarative Automation Bundles project that I created before I installed the extension?

Simply open your project in version 2 of the extension. See [Open an existing Declarative Automation Bundles project](<vscode_ext.md#open-existing-project>).

## What happens if I have an existing project in Visual Studio Code that I want to migrate to Declarative Automation Bundles?

The extension makes it easy convert your Visual Studio Code project to a Databricks project. See [Convert a project to a Databricks project](<vscode_ext.md#convert-project>).

## I see that I can add a cluster to my configuration in the extension. What happens when I run my bundle with this configured?

For jobs, if the setting is toggled on, the configured cluster takes precedence in dev. For pipeline tasks, a new cluster is always created to run the pipeline.

## What Databricks Runtime version is required to use Databricks IDE extension?

Databricks Runtime version 11.2 and above is required for basic extension functionality, such as deploying bundles and running notebooks. Databricks Runtime version 13.3 and above is required for features that rely on Databricks Connect, such as debugging notebook cells.

## How does dbx by Databricks Labs relate to the Databricks IDE extension?

The main features of [dbx by Databricks Labs](https://learn.microsoft.com/en-us/azure/databricks/archive/dev-tools/dbx/) include:

- Project scaffolding.
- Limited local development through the `dbx execute` command.
- CI/CD for Lakeflow Jobs.

The Databricks IDE extension enables local development and remotely running Python code files on Azure Databricks clusters, and remotely running Python code files and notebooks in Lakeflow Jobs. `dbx` can continue to be used for project scaffolding and CI/CD for jobs.

## What happens if I already have an existing Azure Databricks configuration profile that I created through the Databricks CLI?

You can select your existing configuration profile when you configure the Databricks IDE extension. With the extension and your project opened, do the following:

1. In the **Configuration** view, click **Auth Type**, and then click the gear (**Sign in to Databricks workspace**) icon.
2. In the **Command Palette**, select your existing configuration profile.

## Can I use the Databricks IDE extension with a proxy?

Yes. See the recommended solution in [Error when synchronizing through a proxy](<troubleshooting.md#troubleshooting-proxy>).
