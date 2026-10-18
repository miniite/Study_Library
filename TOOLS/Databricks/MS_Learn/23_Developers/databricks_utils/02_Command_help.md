---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_utils/02_Command_help"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-utils"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Utilities ( dbutils ) reference - Command help

[← Utility modules](<01_Utility_modules.md>) · [Data utility (dbutils.data) →](<03_Data_utility_dbutils_data.md>) · section 2/9 of [Databricks Utilities ( dbutils ) reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Understand and learn how to use Databricks Utilities to work with files, object storage, and secrets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-utils](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-utils); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To list commands for a utility module along with a short description of each command, append `.help()` after the name of the utility module. The following example lists available commands for the notebook utility:

```
dbutils.notebook.help()
```

```output
The notebook module.

exit(value: String): void -> This method lets you exit a notebook with a value
run(path: String, timeoutSeconds: int, arguments: Map): String -> This method runs a notebook and returns its exit value
```

To output help for a command, run `dbutils.<utility-name>.help("<command-name>")`. The following example displays help for the file system utilities copy command, `dbutils.fs.cp`:

```
dbutils.fs.help("cp")
```

```output
/**
* Copies a file or directory, possibly across FileSystems.
*
* Example: cp("/mnt/my-folder/a", "dbfs:/a/b")
*
* @param from FileSystem URI of the source file or directory
* @param to FileSystem URI of the destination file or directory
* @param recurse if true, all files and directories will be recursively copied
* @return true if all files were successfully copied
*/
cp(from: java.lang.String, to: java.lang.String, recurse: boolean = false): boolean
```
