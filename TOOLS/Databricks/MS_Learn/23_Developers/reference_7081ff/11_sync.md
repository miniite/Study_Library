---
id: "TOOLS/Databricks/MS_Learn/23_Developers/reference_7081ff/11_sync"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configuration reference - sync

[← scripts](<10_scripts.md>) · [targets →](<12_targets.md>) · section 11/15 of [Configuration reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/15)** - Configuration reference for databricks.yml
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The files and file paths to include or exclude in the bundle.

| Key | Type | Description |
| --- | --- | --- |
| `exclude` | Sequence | A list of files or folders to exclude from the bundle. See [include and exclude](#sync-include-exclude). |
| `include` | Sequence | A list of files or folders to include in the bundle. See [include and exclude](#sync-include-exclude). |
| `paths` | Sequence | The local folder paths, which can be outside the bundle root, to synchronize to the workspace when the bundle is deployed. See [sync.paths](#sync-paths). |

### include and exclude

The `include` and `exclude` mappings within the `sync` mapping specifies a list of files or folders to include within, or exclude from, bundle deployments, depending on the following rules:

- Based on any list of file and path globs in a `.gitignore` file in the bundle's root, the `include` mapping can contain a list of file globs, path globs, or both, relative to the bundle's root, to explicitly include.
- Based on any list of file and path globs in a `.gitignore` file in the bundle's root, plus the list of file and path globs in the `include` mapping, the `exclude` mapping can contain a list of file globs, path globs, or both, relative to the bundle's root, to explicitly exclude.

All paths to specified files and folders are relative to the location of the bundle configuration file in which they are specified.

The syntax for `include` and `exclude` file and path patterns follow standard `.gitignore` pattern syntax. See [gitignore Pattern Format](https://git-scm.com/docs/gitignore#_pattern_format).

For example, if the following `.gitignore` file contains the following entries:

```
.databricks
my_package/dist
```

And the bundle configuration file contains the following `include` mapping:

```yaml
sync:
  include:
    - my_package/dist/*.whl
```

Then all of the files in the `my_package/dist` folder with a file extension of `*.whl` are included. Any other files in the `my_package/dist` folder are not included.

However, if the bundle configuration file also contains the following `exclude` mapping:

```yaml
sync:
  include:
    - my_package/dist/*.whl
  exclude:
    - my_package/dist/delete-me.whl
```

Then all of the files in the `my_package/dist` folder with a file extension of `*.whl`, except for the file named `delete-me.whl`, are included. Any other files in the `my_package/dist` folder are also not included.

The `sync` mapping can also be declared in the `targets` mapping for a specific target. Any `sync` mapping declared in a target is merged with any top-level `sync` mapping declarations. For example, continuing with the preceding example, the following `include` mapping at the `targets` level merges with the `include` mapping in the top-level `sync` mapping:

```yaml
targets:
  dev:
    sync:
      include:
        - my_package/dist/delete-me.whl
```

Note

The `include` and `exclude` patterns filter only the files found within the folders listed in [sync.paths](#sync-paths). They cannot add files from a folder that no sync path covers. Because `paths` defaults to the bundle root (`.`), `include` and `exclude` apply across the entire bundle root unless you narrow `paths`.

### sync.paths

The `sync` mapping can contain a `paths` mapping that specifies local paths to synchronize to the workspace. The `paths` mapping allows you to share common files across bundles, and can be used to sync files located outside of the bundle root. (The bundle root is the location of the databricks.yml file.) This is especially useful when you have a single repository that hosts multiple bundles and want to share libraries, code files, or configuration.

Specified paths must be relative to files and directories anchored at the folder where the `paths` mapping is set. If one or more path values traverse up the directory to an ancestor of the bundle root, the root path is dynamically determined to ensure that the folder structure remains intact. For example, if the bundle root folder is named `my_bundle` then this configuration in `databricks.yml` syncs the `common` folder located one level above the bundle root and the bundle root itself:

```yaml
sync:
  paths:
    - ../common
    - .
```

A deploy of this bundle results in the following folder structure in the workspace:

```
common/
  common_file.txt
my_bundle/
  databricks.yml
  src/
    ...
```

#### Combining paths with include and exclude

The `paths`, `include`, and `exclude` mappings are applied in order: `paths` selects the folders to synchronize, then `include` and `exclude` filter the files found within those folders. Write `include` and `exclude` globs relative to the bundle root (the location of the `databricks.yml` file), the same as when `paths` is not set. When a `paths` value traverses above the bundle root and the sync root expands to a common ancestor, the Databricks CLI automatically re-anchors your `include` and `exclude` globs to the new sync root, so you do not need to adjust them.

The following example synchronizes both the `../common` folder and the bundle root, includes any `.whl` files that `.gitignore` would otherwise exclude, and excludes a single file:

```yaml
sync:
  paths:
    - ../common
    - .
  include:
    - my_package/dist/*.whl
  exclude:
    - my_package/dist/delete-me.whl
```
