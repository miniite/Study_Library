---
id: "TOOLS/Databricks/MS_Learn/23_Developers/reference_7081ff/15_Common_objects"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configuration reference - Common objects

[← workspace](<14_workspace.md>) · [overview ↑](<_index.md>) · section 15/15 of [Configuration reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 15/15)** - Configuration reference for databricks.yml
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### git

**`Type: Map`**

Defines git version control details. This is useful for propagating deployment metadata that can be used later to identify resources. For example, you can trace the repository origin of a job deployed by CI/CD.

Whenever you run a `bundle` command such as `validate`, `deploy` or `run`, the `bundle` command populates the command's configuration tree with the following default settings:

To retrieve or override Git settings, your bundle must be within a directory that is associated with a Git repository, for example a local directory that is initialized by running the `git clone` command. If the directory is not associated with a Git repository, these Git settings are empty.

| Key | Type | Description |
| --- | --- | --- |
| `branch` | String | The current Git branch name. This is the same value that you would get if you ran the command `git branch --show-current` from your cloned repo. You can use [substitutions](<../variables/01_Substitutions.md#substitutions>) to refer to this value with your bundle configuration files, as `${bundle.git.branch}`. |
| `origin_url` | String | The origin URL of the repository. This is the same value that you would get if you ran the command `git config --get remote.origin.url` from your cloned repo. You can use [substitutions](<../variables/01_Substitutions.md#substitutions>) to refer to this value with your bundle configuration files, as `${bundle.git.origin_url}`. |

#### Examples

You can override the `origin_url` and `branch` settings within the `git` mapping of your top-level `bundle` mapping if needed:

```yaml
bundle:
  git:
    origin_url: <some-non-default-origin-url>
    branch: <some-non-current-branch-name>
```
