---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_connect_legacy/18_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Connect for Databricks Runtime 12.2 LTS and below - Troubleshooting

[← Access Databricks Utilities](<17_Access_Databricks_Utilities.md>) · [Authentication using Microsoft Entra ID tokens →](<19_Authentication_using_Microsoft_Ent.md>) · section 18/20 of [Databricks Connect for Databricks Runtime 12.2 LTS and below](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 18/20)** - Learn how to use Databricks Connect to connect your favorite IDE, notebook server, or custom applications to Azure Databricks clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Run `databricks-connect test` to check for connectivity issues. This section describes some common issues you may encounter with Databricks Connect and how to resolve them.

### In this section:

- [Python version mismatch](#python-version-mismatch)
- [Server not enabled](#server-not-enabled)
- [Conflicting PySpark installations](#conflicting-pyspark-installations)
- [Conflicting `SPARK_HOME`](#conflicting-spark_home)
- [Conflicting or Missing `PATH` entry for binaries](#conflicting-or-missing-path-entry-for-binaries)
- [Conflicting serialization settings on the cluster](#conflicting-serialization-settings-on-the-cluster)
- [Cannot find `winutils.exe` on Windows](#cannot-find-winutilsexe-on-windows)
- [The filename, directory name, or volume label syntax is incorrect on Windows](#the-filename-directory-name-or-volume-label-syntax-is-incorrect-on-windows)

### Python version mismatch

Check the Python version you are using locally has at least the same minor release as the version on the cluster (for example, `3.9.16` versus `3.9.15` is OK, `3.9` versus `3.8` is not).

If you have multiple Python versions installed locally, ensure that Databricks Connect is using the right one by setting the `PYSPARK_PYTHON` environment variable (for example, `PYSPARK_PYTHON=python3`).

### Server not enabled

Ensure the cluster has the Spark server enabled with `spark.databricks.service.server.enabled true`. You should see the following lines in the driver log if it is:

```
../../.. ..:..:.. INFO SparkConfUtils$: Set spark config:
spark.databricks.service.server.enabled -> true
...
../../.. ..:..:.. INFO SparkContext: Loading Spark Service RPC Server
../../.. ..:..:.. INFO SparkServiceRPCServer:
Starting Spark Service RPC Server
../../.. ..:..:.. INFO Server: jetty-9...
../../.. ..:..:.. INFO AbstractConnector: Started ServerConnector@6a6c7f42
{HTTP/1.1,[http/1.1]}{0.0.0.0:15001}
../../.. ..:..:.. INFO Server: Started @5879ms
```

### Conflicting PySpark installations

The `databricks-connect` package conflicts with PySpark. Having both installed will cause errors when initializing the Spark context in Python. This can manifest in several ways, including “stream corrupted” or “class not found” errors. If you have PySpark installed in your Python environment, ensure it is uninstalled before installing databricks-connect. After uninstalling PySpark, make sure to fully re-install the Databricks Connect package:

```bash
pip3 uninstall pyspark
pip3 uninstall databricks-connect
pip3 install --upgrade "databricks-connect==12.2.*"  # or X.Y.* to match your specific cluster version.
```

### Conflicting `SPARK_HOME`

If you have previously used Spark on your machine, your IDE may be configured to use one of those other versions of Spark rather than the Databricks Connect Spark. This can manifest in several ways, including “stream corrupted” or “class not found” errors. You can see which version of Spark is being used by checking the value of the `SPARK_HOME` environment variable:

#### Python

```python
import os
print(os.environ['SPARK_HOME'])
```

#### Scala

```scala
println(sys.env.get("SPARK_HOME"))
```

#### Java

```java
System.out.println(System.getenv("SPARK_HOME"));
```

#### Resolution

If `SPARK_HOME` is set to a version of Spark other than the one in the client, you should unset the `SPARK_HOME` variable and try again.

Check your IDE environment variable settings, your `.bashrc`, `.zshrc`, or `.bash_profile` file, and anywhere else environment variables might be set. You will most likely have to quit and restart your IDE to purge the old state, and you may even need to create a new project if the problem persists.

You should not need to set `SPARK_HOME` to a new value; unsetting it should be sufficient.

### Conflicting or Missing `PATH` entry for binaries

It is possible your PATH is configured so that commands like `spark-shell` will be running some other previously installed binary instead of the one provided with Databricks Connect. This can cause `databricks-connect test` to fail. You should make sure either the Databricks Connect binaries take precedence, or remove the previously installed ones.

If you can't run commands like `spark-shell`, it is also possible your PATH was not automatically set up by `pip3 install` and you'll need to add the installation `bin` dir to your PATH manually. It's possible to use Databricks Connect with IDEs even if this isn't set up. However, the `databricks-connect test` command will not work.

### Conflicting serialization settings on the cluster

If you see “stream corrupted” errors when running `databricks-connect test`, this may be due to incompatible cluster serialization configs. For example, setting the `spark.io.compression.codec` config can cause this issue. To resolve this issue, consider removing these configs from the cluster settings, or setting the configuration in the Databricks Connect client.

### Cannot find `winutils.exe` on Windows

If you are using Databricks Connect on Windows and see:

```
ERROR Shell: Failed to locate the winutils binary in the hadoop binary path
java.io.IOException: Could not locate executable null\bin\winutils.exe in the Hadoop binaries.
```

Follow the instructions to [configure the Hadoop path on Windows](https://cwiki.apache.org/confluence/display/HADOOP2/Hadoop2OnWindows).

### The filename, directory name, or volume label syntax is incorrect on Windows

If you are using Windows and Databricks Connect and see:

```
The filename, directory name, or volume label syntax is incorrect.
```

Either Java or Databricks Connect was installed into a directory with a [space in your path](https://stackoverflow.com/questions/47028892/why-does-spark-shell-fail-with-the-filename-directory-name-or-volume-label-sy). You can work around this by either installing into a directory path without spaces, or configuring your path using the [short name form](https://stackoverflow.com/questions/892555/how-do-i-specify-c-program-files-without-a-space-in-it-for-programs-that-cant).
