---
id: "TOOLS/Databricks/MS_Learn/23_Developers/direct"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/direct"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate to the direct deployment engine

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/direct)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to migrate your bundles to the direct engine to deploy without Terraform.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/direct](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/direct); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Declarative Automation Bundles was originally built on top of the [Databricks Terraform provider](https://registry.terraform.io/providers/databricks/databricks/latest) to manage deployments. However, Databricks CLI versions 0.279.0 and above support two different deployment engines: *terraform* and *direct*. The direct deployment engine provides significant advantages and does not depend on Terraform.

New bundles created using Databricks CLI version 1.3.0 and above use the direct deployment engine by default. Bundles still using the Terraform deployment engine are automatically migrated to the direct engine, so no configuration is required. See [Start using direct deployment](#start-using-direct-deployment).

To prevent auto-migration, set `bundle.engine: terraform` or `DATABRICKS_BUNDLE_ENGINE=terraform`. This prevents auto-migration on all Databricks CLI versions. On Databricks CLI versions up to 1.19, the Terraform engine continues to be used. On Databricks CLI version 1.20.0 and above, it results in an error. See [Direct deploy a new bundle](#config).

Important

In Databricks CLI version 1.20.0, the Terraform deployment engine was removed. The Databricks CLI can still auto-migrate bundles with Terraform state to the direct engine, but if the auto-migration fails, the deploy is aborted. To continue using the Terraform deployment engine, [pin to Databricks CLI version 1.19](<reference_7081ff/_index.md>). See [Declarative Automation Bundles will soon default to use the direct deployment engine](https://learn.microsoft.com/en-us/azure/databricks/release-notes/whats-coming#dabs-direct).

## Direct deployment advantages

The new direct deployment engine uses the [Databricks Go SDK](<sdk_go/_index.md>) and has the following benefits:

- **Faster deployments**: Bundle deployments are up to 40% faster.
- **More powerful and detailed validation and planning**: Detailed diffs of changes using `bundle plan -o json` reports per-field details explaining what triggered a given action.
- **Replayable plans**: `bundle deploy --plan plan.json` executes a previously created plan, ensuring that only approved actions reach production and faster deployments because plan calculation is skipped.
- **Simple setup**: Issues with firewalls, proxies, and custom provider registries are avoided.
- **More resources**: Additional resources such as catalogs, external locations, AI Search endpoints, and Genie spaces are supported.
- **Immutable folders**: Assets can optionally be deployed to an immutable, read-only folder for tamper protection and deployment consistency. See [immutable\_folder](<reference_7081ff/_index.md>).

## Start using direct deployment

The direct deployment engine is the default for new bundles created with Databricks CLI version 1.3.0 and above. In Databricks CLI version 1.14 and above, bundles using the Terraform engine are automatically migrated to the direct engine on deploy.

In Databricks CLI versions 1.8 and above, you can migrate a bundle to the direct engine by setting `engine: direct`. See [Direct deploy a new bundle](#config).

### Direct deploy a new bundle

To set the direct deployment engine explicitly, do either of the following:

- Set `bundle.engine` in your databricks.yml:

  ```yaml
  bundle:
    engine: direct
  ```
- Set the `DATABRICKS_BUNDLE_ENGINE` environment variable and deploy:

  ```bash
  DATABRICKS_BUNDLE_ENGINE=direct databricks bundle deploy -t my_target
  ```

If both the configuration and the environment variable are set, the configuration takes precedence.

## Deployment engine comparison

The new direct deployment engine mostly behaves the same as the Terrform deployment engine, but there are some differences.

### Resource state diff calculation

Unlike Terraform which maintains a single resource state (a mix of local configuration and remote state), the new engine keeps these separate and only records local configuration in its state file.

The resources state diff calculation is done in two steps:

1. The local bundle configuration is compared to the snapshot configuration used for the most recent deployment. The remote state plays no role.
2. The remote state is compared to the snapshot configuration used for the most recent deployment.

The result is that:

- `databricks.yml` resource changes are never ignored and will always trigger an update.
- Resource fields not handled by the implementation do not trigger an inconsistent result error. These resources are deployed successfully by the direct engine, but this can result in a drift. The deployed resources are updated during the next plan or deploy.

### Removed configuration settings

The two engines handle settings that you remove from your bundle configuration differently:

- With the Terraform engine, removing a set field from your `databricks.yml` leaves the corresponding value unchanged in the platform. Terraform only manages fields that are explicitly present in the configuration, so a removed field retains whatever value it had at the time of the last deployment.
- With the direct engine, removing a set field from your `databricks.yml` reverts the value to the resource's default. Because the direct engine compares your local configuration to the previous snapshot, a field that is no longer present is treated as a change, and the resource is updated to its default value on the next deployment.

To persist a value, set it explicitly in your configuration rather than relying on the previously deployed value.

### Resource substitution lookup

Resource substitutions are available for resolving resource IDs, for example, `${resources.jobs.my_job.id}`. See [Substitutions](<variables/01_Substitutions.md#substitutions>). The resolution of resource substitutions in the direct deployment engine is performed in two steps:

1. References pointing to fields that are present in the local config are resolved to the value provided in the local config.
2. References that are not present in the local config are resolved from the remote state. This is the state fetched using the appropriate `GET` request for a given resource.

The schema that is used to resolve a `${resource.*}` substitution is in the file [out.fields.txt](https://github.com/databricks/cli/blob/main/acceptance/bundle/refschema/out.fields.txt). The fields marked as `ALL` and `STATE` can be used for local resolution. The fields marked as `ALL` or `REMOTE` can be used for remote resolution.

### Resource compatibility

The following resources require the direct deployment engine and are not supported with the Terraform deployment engine:

- [Cluster policies](<resources/_index.md>)
- [Unity Catalog catalogs](<resources/09_catalogs.md#catalogs>)
- [Unity Catalog external locations](<resources/_index.md>)
- [Unity Catalog secrets](<resources/_index.md>)
- [Genie spaces](<resources/_index.md>)
- [Instance pools](<resources/_index.md>)
- [Job runs](<resources/_index.md>)
- [AI Search endpoints](<resources/_index.md>)
- [MCP services](<resources/_index.md>)
- [Model provider services](<resources/_index.md>)
- [Model services](<resources/_index.md>)
- [Postgres snapshot schedules](<resources/_index.md>)

In addition, the `lifecycle.started` field is available only in the direct deployment engine, and only for `apps`, `clusters`, and `sql_warehouses`. When set to `true`, it deploys the resource in started mode. See [lifecycle](<resources/84_Common_objects.md#lifecycle>).
