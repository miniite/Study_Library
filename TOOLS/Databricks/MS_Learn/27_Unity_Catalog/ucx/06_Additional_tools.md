---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/ucx/06_Additional_tools"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/ucx"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use the UCX utilities to upgrade your workspace to Unity Catalog - Additional tools

[← Step 3. Run the table migration workflow](<05_Step_3_Run_the_table_migration_wor.md>) · [overview ↑](<_index.md>) · section 6/6 of [Use the UCX utilities to upgrade your workspace to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn about UCX, the Databricks Labs project that helps you upgrade your non-Unity-Catalog workspace to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/ucx](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/ucx); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

UCX also includes:

- Utilities for enabling [Hive metastore federation](<../../06_Data_guides/hms_federation_concepts/_index.md>), the Azure Databricks integration tool that enables Unity Catalog to govern tables registered in a Hive metastore:

  - `enable-hms-federation`
  - `create-federated-catalog`

  Hive metastore federation aids in migration by enabling you to run workloads on both your legacy Hive metastore and its mirror in Unity Catalog, easing the transition to Unity Catalog. For more information about using Hive metastore federation in a migration scenario, see [How do you use Hive metastore federation during migration to Unity Catalog?](<../../06_Data_guides/hms_federation_concepts/_index.md>).
- Debugging tools and other utilities to help you succeed with your migration.

For more information, see your UCX-generated README notebook and the [UCX project documentation](https://databrickslabs.github.io/ucx/docs/gettingstarted/).

## Upgrade your UCX installation

The UCX project is updated regularly. To upgrade your UCX installation to the latest version:

1. Verify that UCX is installed.

   ```bash
   databricks labs installed

   Name  Description                            Version
   ucx   Unity Catalog Migration Toolkit (UCX)  0.20.0
   ```
2. Run the upgrade:

   ```bash
   databricks labs upgrade ucx
   ```

## Get help

For help with the UCX CLI, run:

```bash
databricks labs ucx --help
```

For help with a specific UCX command, run:

```bash
databricks labs ucx <command> --help
```

To troubleshoot issues:

- Run `--debug` with any command to enable [debug logs](https://databrickslabs.github.io/ucx/docs/reference/troubleshooting/#ucx-command-lines).
- See the [UCX troubleshooting guide](https://databrickslabs.github.io/ucx/docs/reference/troubleshooting/) for more details.

To file an issue or feature request, file a [GitHub issue](https://github.com/databrickslabs/ucx/issues/new/choose).

## UCX release notes

See the [changelog](https://github.com/databrickslabs/ucx/blob/main/CHANGELOG.md) in the UCX GitHub repo.
