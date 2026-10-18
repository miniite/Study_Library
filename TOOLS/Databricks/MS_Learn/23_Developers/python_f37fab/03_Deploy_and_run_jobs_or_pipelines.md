---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_f37fab/03_Deploy_and_run_jobs_or_pipelines"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Bundle configuration in Python - Deploy and run jobs or pipelines

[← Create a project from the template](<02_Create_a_project_from_the_template.md>) · [Update existing bundles →](<04_Update_existing_bundles.md>) · section 3/8 of [Bundle configuration in Python](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Learn how to work with Python support for Declarative Automation Bundles
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python/](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To deploy the bundle to the development target, use the [bundle deploy command](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#deploy) from the bundle project root:

```bash
databricks bundle deploy --target dev
```

This command deploys everything defined for the bundle project. For example, a project created using the default template deploys a job called `[dev yourname] my_pydabs_project_job` to your workspace. You can find that job by navigating to **Jobs & Pipelines** in your Databricks workspace.

After the bundle is deployed, you can use the [bundle summary command](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#summary) to review everything that is deployed:

```bash
databricks bundle summary --target dev
```

Finally, to run a job or pipeline, use the [bundle run command](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#run):

```bash
databricks bundle run my_pydabs_project_job
```
