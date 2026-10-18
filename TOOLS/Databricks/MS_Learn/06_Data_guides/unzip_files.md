---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/unzip_files"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/files/unzip-files"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Expand and read Zip compressed files

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/files/unzip-files)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to unzip and read data from Zip compressed files using Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/files/unzip-files](https://learn.microsoft.com/en-us/azure/databricks/files/unzip-files); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use the `unzip` Bash command to expand Zip (`.zip`) compressed files or directories of files. The Azure Databricks `%sh` [magic command](<../20_Notebooks/notebooks_code/_index.md>) enables execution of arbitrary Bash code, including the `unzip` command.

Apache Spark provides native codecs for interacting with compressed Parquet files. Most Parquet files written by Azure Databricks end with `.snappy.parquet`, indicating they use snappy compression.

## Download and unzip the file

Use `curl` to download the compressed file and then `unzip` to expand the data. The following example uses a zipped CSV file downloaded from the internet. See [Download data from the internet](<download_internet_files.md>).

```bash
%sh curl https://resources.lendingclub.com/LoanStats3a.csv.zip --output /tmp/LoanStats3a.csv.zip
unzip /tmp/LoanStats3a.csv.zip
```

## Move the file to a volume

Now move the expanded file to a Unity Catalog volume:

```python
%sh mv /tmp/LoanStats3a.csv /Volumes/my_catalog/my_schema/my_volume/LoanStats3a.csv
```

In this example, the downloaded data has a comment in the first row and a header in the second. Now that you have moved and expanded the data, use standard options for reading CSV files, for example:

```python
df = spark.read.format("csv").option("skipRows", 1).option("header", True).load("/Volumes/my_catalog/my_schema/my_volume/LoanStats3a.csv")
display(df)
```
