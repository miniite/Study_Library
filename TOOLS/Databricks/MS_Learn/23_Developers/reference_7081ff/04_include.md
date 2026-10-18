---
id: "TOOLS/Databricks/MS_Learn/23_Developers/reference_7081ff/04_include"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configuration reference - include

[← experimental](<03_experimental.md>) · [permissions →](<05_permissions.md>) · section 4/15 of [Configuration reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/15)** - Configuration reference for databricks.yml
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Sequence`**

Specifies a list of path globs that contain configuration files to include within the bundle. These path globs are relative to the location of the bundle configuration file in which the path globs are specified. Aside from `databricks.yml`, you must use the `include` array to specify all configuration files to include within the bundle.

Tip

To include or exclude other files in the bundle, use [include and exclude](#sync-include-exclude).

This `include` array can appear only as a top-level mapping.

The following example configuration includes three configuration files. These files are in the same folder as the bundle configuration file:

```yaml
include:
  - 'bundle.artifacts.yml'
  - 'bundle.resources.yml'
  - 'bundle.targets.yml'
```

The following example configuration includes all files with filenames that begin with `bundle` and end with `.yml`. These files are in the same folder as the bundle configuration file:

```yaml
include:
  - 'bundle*.yml'
```
