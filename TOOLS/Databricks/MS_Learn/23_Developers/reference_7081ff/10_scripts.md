---
id: "TOOLS/Databricks/MS_Learn/23_Developers/reference_7081ff/10_scripts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configuration reference - scripts

[← run\_as](<09_run_as.md>) · [sync →](<11_sync.md>) · section 10/15 of [Configuration reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/15)** - Configuration reference for databricks.yml
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The scripts that can be run using `bundle run`. Each named script in the `scripts` mapping contains content with commands. See [Execute scripts](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#scripts).

*Added in Databricks CLI version 0.259.0*

```yaml
scripts:
  <script-name>:
    <script-field-name>: <script-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `content` | String | The commands to run *Added in Databricks CLI version 0.259.0* |
| `env` | Map | A map of environment variables to export when running the script. Values can reference `${bundle.*}`, `${workspace.*}`, and `${var.*}` and are resolved before the script runs. Reference them from `content` with `$NAME`. *Added in Databricks CLI version 1.8.0* |

#### Examples

```yaml
scripts:
  my_script:
    content: uv run pytest -m dev
```

The following example passes the bundle target and a custom variable to the script as environment variables:

```yaml
scripts:
  deploy_report:
    env:
      TARGET: ${bundle.target}
      CATALOG: ${var.catalog}
    content: uv run python report.py --target "$TARGET" --catalog "$CATALOG"
```
