---
id: "TOOLS/Databricks/MS_Learn/23_Developers/troubleshooting_8ea652"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/troubleshooting"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshooting Databricks Connect for Python

**Learn page** · `troubleshooting` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/troubleshooting)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to troubleshoot common issues with Databricks Connect for Python. Databricks Connect allows you to connect popular applications to Azure Databricks clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/troubleshooting](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/troubleshooting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This article covers Databricks Connect for Databricks Runtime 13.3 LTS and above.

This article provides troubleshooting information for Databricks Connect for Python. Databricks Connect enables you to connect popular IDEs, notebook servers, and custom applications to Azure Databricks clusters. See [Databricks Connect](<databricks_connect_fba110.md>). For the Scala version of this article, see [Troubleshooting Databricks Connect for Scala](<troubleshooting_8ce36c.md>).

## Error: StatusCode.UNAVAILABLE, StatusCode.UNKNOWN, DNS resolution failed, or Received http2 header with status 500

**Issue**: When you try to run code with Databricks Connect, you get an error messages that contains strings such as `StatusCode.UNAVAILABLE`, `StatusCode.UNKNOWN`, `DNS resolution failed`, or `Received http2 header with status: 500`.

**Possible cause**: Databricks Connect cannot reach your cluster.

**Recommended solutions**:

- Check to make sure that your workspace instance name is correct. If you use environment variables, check to make sure the related environment variable is available and correct on your local development machine.
- Check to make sure that your cluster ID is correct. If you use environment variables, check to make sure the related environment variable is available and correct on your local development machine.
- Check to make sure that your cluster has the correct custom cluster version that is compatible with Databricks Connect.

## Python version mismatch

Check the Python version you are using locally has at least the same minor release as the version on the cluster (for example, `3.10.11` versus `3.10.10` is OK, `3.10` versus `3.9` is not). For supported versions, see the [version support matrix](<requirements.md#versions>).

If you have multiple Python versions installed locally, ensure that Databricks Connect is using the right one by setting the `PYSPARK_PYTHON` environment variable (for example, `PYSPARK_PYTHON=python3`).

## Conflicting PySpark installations

The `databricks-connect` package conflicts with PySpark. Having both installed will cause errors when initializing the Spark context in Python. This can manifest in several ways, including “stream corrupted” or “class not found” errors. If you have `pyspark` installed in your Python environment, ensure it is uninstalled before installing `databricks-connect`. After uninstalling PySpark, make sure to fully re-install the Databricks Connect package:

```bash
pip3 uninstall pyspark
pip3 uninstall databricks-connect
pip3 install --upgrade "databricks-connect==14.0.*"  # or X.Y.* to match your specific cluster version.
```

Databricks Connect and PySpark are mutually exclusive, but it is possible to use Python virtual environments to do remote development with `databricks-connect` in your IDE and local testing with `pyspark` in a terminal. However, Databricks recommends that you use Databricks Connect for Python with [serverless compute](<cluster_config/_index.md>) for all testing, for the following reasons:

- Databricks Runtime, and hence `databricks-connect`, contains features that are not available in the OSS `pyspark`.
- Testing with `databricks-connect` and serverless is faster than testing using `pyspark` locally.
- Unity Catalog integrations are not available in `pyspark`, so there will be no permissions enforced when you test using `pyspark` locally.
- For testing end-to-end with an external dependency such as Databricks compute, integration tests, as opposed to unit tests, are best.

If you still choose to connect to a local Spark cluster, you can specify a [connection string](https://github.com/apache/spark/blob/master/sql/connect/docs/client-connection-string.md) using the following:

```python
connection_string = "sc://localhost"
DatabricksSession.builder.remote(connection_string).getOrCreate()
```

## Errors connecting to Apache Spark server

Databricks Connect is built against Databricks Runtime, which has different dependencies than open source Apache Spark. Attempting to connect to an open source Apache Spark server (for example, a locally running Apache Spark 3.5.x Spark Connect server at `sc://localhost`), results in errors such as class not found, API behavior mismatches, or serialization failures. In particular, Databricks Connect 15.4 and 16.4 are incompatible with Apache Spark 3.5.x because they use a different version of the `json4s` library.

Use a Databricks cluster or serverless compute instead of an open source Apache Spark server. See [Compute configuration for Databricks Connect](<cluster_config/_index.md>).

## Conflicting or Missing `PATH` entry for binaries

It is possible your PATH is configured so that commands like `spark-shell` will be running some other previously installed binary instead of the one provided with Databricks Connect. You should make sure either the Databricks Connect binaries take precedence, or remove the previously installed ones.

If you can't run commands like `spark-shell`, it is also possible your PATH was not automatically set up by `pip3 install` and you'll need to add the installation `bin` dir to your PATH manually. It's possible to use Databricks Connect with IDEs even if this isn't set up.

## The filename, directory name, or volume label syntax is incorrect on Windows

If you are using Databricks Connect on Windows and see:

```
The filename, directory name, or volume label syntax is incorrect.
```

Databricks Connect was installed into a directory with a [space in your path](https://stackoverflow.com/questions/47028892/why-does-spark-shell-fail-with-the-filename-directory-name-or-volume-label-sy). You can work around this by either installing into a directory path without spaces, or configuring your path using the [short name form](https://stackoverflow.com/questions/892555/how-do-i-specify-c-program-files-without-a-space-in-it-for-programs-that-cant).
