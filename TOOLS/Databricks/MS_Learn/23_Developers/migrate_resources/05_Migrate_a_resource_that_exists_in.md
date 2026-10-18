---
id: "TOOLS/Databricks/MS_Learn/23_Developers/migrate_resources/05_Migrate_a_resource_that_exists_in"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/migrate-resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate existing resources to a bundle - Migrate a resource that exists in two workspaces

[← Bind a resource to its remote counterpart](<04_Bind_a_resource_to_its_remote_coun.md>) · [overview ↑](<_index.md>) · section 5/5 of [Migrate existing resources to a bundle](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to generate bundle resource configuration for an existing resource, such as a job or pipeline, add it to a bundle and bind to the existing resource in the workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/migrate-resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/migrate-resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In some setups, the same resource may exist in more than one workspace. For example, the same job might be in a development and a production workspace. If the existing job is added to the bundle and then the bundle is deployed to one of these workspaces, duplicate jobs are created. To prevent this, use `databricks bundle generate` and `databricks bundle deployment bind` together:

1. Define the dev and prod targets in your bundle `databricks.yml`.
2. Generate bundle configuration for the resource (in this example, a job) in the dev target:

   ```bash
   databricks bundle generate job --existing-job-id <dev_job_id> –-target dev
   ```
3. The configuration of the resource in prod will likely be different than the configuration of the resource in dev, so now that you have generated configuration for the resource, define the production-specific settings for the resource (in the prod target) in the bundle.

   ```yaml
   targets:
     dev:
       default: true
       #...
     prod:
       #...
       resources:
         jobs:
           my_job:
             # Job prod settings
   ```
4. Bind the resource in the bundle to the existing job in the dev and prod targets:

   ```bash
   databricks bundle deployment bind my_job <dev_job_id> --target dev
   ```

   ```bash
   databricks bundle deployment bind my_job <prod_job_id> --target prod
   ```

The bundle can now be deployed to the two environments:

```bash
databricks bundle deploy --target dev
```

```bash
databricks bundle deploy --target prod
```
