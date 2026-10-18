---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/volumes/05_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/volumes/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What are Unity Catalog volumes? - Limitations

[← Reserved paths for volumes](<04_Reserved_paths_for_volumes.md>) · [overview ↑](<_index.md>) · section 5/5 of [What are Unity Catalog volumes?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how Unity Catalog volumes govern access to non-tabular data, with managed and external options for different storage needs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/volumes/](https://learn.microsoft.com/en-us/azure/databricks/volumes/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You must use Unity Catalog-enabled compute to interact with Unity Catalog volumes.

The following table outlines Unity Catalog volume limitations based on the version of Databricks Runtime:

| Databricks Runtime version | Limitations |
| --- | --- |
| All supported Databricks Runtime versions | - Volumes don't support `dbutils.fs` commands distributed to executors. - Unity Catalog UDFs don't support accessing volume file paths. - You can't access volumes from RDDs. - You can't use the legacy spark-submit task with JARs stored in a volume. Instead, use the JAR task. See [JAR task for jobs](<../../07_Data_Engineering/jar.md>). - You can't define dependencies to other libraries accessed through volume paths inside a wheel or JAR file. - You can't list Unity Catalog objects using the `/Volumes/<catalog-name>` or `/Volumes/<catalog-name>/<schema-name>` patterns. You must use a fully-qualified path that includes a volume name, in the form `Volumes/<catalog-name>/<schema-name>/<volume-name>`. For example, `dbutils.fs.ls("/Volumes/MyCatalog/MySchema/MyVolume")` - `%sh mv` is not supported for moving files between volumes. Use `dbutils.fs.mv` or `%sh cp` instead. - You can't create a custom Hadoop file system with volumes. For example, using `new Path("dbfs:/Volumes/main/default/test-volume/file.txt")` to create an `org.apache.hadoop.fs.path` object won't work. - Volumes aren't available in Azure Government regions or workspaces with FedRAMP compliance. - You must use the path format with a `dbfs:/` scheme in the Azure Data Factory library configuration panel, for example, `dbfs:/Volumes/<catalog-name>/<schema-name>/<volume-name>/file`. |
| 14.3 LTS and above | - On compute with dedicated access mode (formerly single user access mode), you can't access volumes from threads and subprocesses in Scala. |
| 14.2 and below | - On compute configured with standard access mode (formerly shared access mode), you can't use UDFs to access volumes.   - Both Python or Scala have access to FUSE from the driver but not from executors.   - Scala code that performs I/O operations can run on the driver but not the executors. - On compute configured with dedicated access mode, there is no support for FUSE in Scala, Scala IO code accessing data using volume paths, or Scala UDFs. Python UDFs are supported in dedicated access mode. |

## Additional resources

The following articles provide more information about working with volumes:

- [Create and manage Unity Catalog volumes](<../utility_commands.md>).
- [Work with files in Unity Catalog volumes](<../volume_files/_index.md>).
- [Store files in My Files](https://learn.microsoft.com/en-us/azure/databricks/volumes/my-files).
- [Analyze files in volumes with a Genie Agent](<../../11_Genie/volumes/_index.md>).
- [Explore storage and find data files](<../files.md>).
- [Managed versus external volumes](#diff).
- [Privileges for Unity Catalog volumes](<../privileges.md>).
