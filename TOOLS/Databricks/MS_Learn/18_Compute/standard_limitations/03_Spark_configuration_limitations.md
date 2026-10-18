---
id: "TOOLS/Databricks/MS_Learn/18_Compute/standard_limitations/03_Spark_configuration_limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/standard-limitations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Standard compute requirements and limitations - Spark configuration limitations

[← Runtime-dependent limitations](<02_Runtime_dependent_limitations.md>) · [overview ↑](<_index.md>) · section 3/3 of [Standard compute requirements and limitations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn about limitations and requirements for standard compute access mode.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/standard-limitations](https://learn.microsoft.com/en-us/azure/databricks/compute/standard-limitations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

On Databricks Runtime 19 and above, you can't set the following Spark configuration properties in standard access mode. Creating or editing a cluster that sets any of these properties, or a property that begins with one of the listed prefixes (shown with a trailing `.*`), fails with an error. Remove these properties from your cluster configuration, compute policies, and job definitions before upgrading.

| Category | Restricted Spark configuration properties |
| --- | --- |
| JVM, classpath, and native library options | `spark.driver.extraJavaOptions`, `spark.driver.defaultJavaOptions`, `spark.executor.extraJavaOptions`, `spark.executor.defaultJavaOptions`, `spark.yarn.am.extraJavaOptions`, `spark.yarn.am.defaultJavaOptions`, `spark.driver.extraClassPath`, `spark.executor.extraClassPath`, `spark.driver.extraLibraryPath`, `spark.executor.extraLibraryPath` |
| Environment variable injection | `spark.executorEnv.*`, `spark.yarn.appMasterEnv.*`, `spark.kubernetes.driverEnv.*` |
| Libraries, JARs, and files | `spark.jars`, `spark.jars.packages`, `spark.jars.ivy`, `spark.jars.ivySettings`, `spark.jars.repositories`, `spark.files`, `spark.archives`, `spark.submit.pyFiles`, `spark.sql.maven.additionalRemoteRepositories`, `spark.yarn.jars`, `spark.yarn.archive`, `spark.yarn.dist.jars`, `spark.yarn.dist.files`, `spark.yarn.dist.archives`, `spark.yarn.dist.pyFiles`, `spark.yarn.dist.forceDownloadSchemes` |
| Hive metastore JARs | `spark.sql.hive.metastore.jars`, `spark.sql.hive.metastore.jars.path` |
| Python and R executables | `spark.pyspark.python`, `spark.pyspark.driver.python`, `spark.r.command`, `spark.r.driver.command`, `spark.r.shell.command` |
| Kubernetes pod configuration | `spark.kubernetes.container.image`, `spark.kubernetes.driver.container.image`, `spark.kubernetes.executor.container.image`, `spark.kubernetes.driver.podTemplateFile`, `spark.kubernetes.executor.podTemplateFile`, `spark.kubernetes.driver.volumes.*`, `spark.kubernetes.executor.volumes.*`, `spark.kubernetes.driver.secrets.*`, `spark.kubernetes.executor.secrets.*` |
| Local file system access | `spark.connect.copyFromLocalToFs.allowDestLocal`, `spark.sql.artifact.copyFromLocalToFs.allowDestLocal` |
| Azure Databricks isolation and access control | `spark.databricks.pyspark.enableProcessIsolation`, `spark.databricks.pyspark.enablePy4JSecurity`, `spark.databricks.pyspark.runAsLowPrivilegeUser`, `spark.databricks.pyspark.enableIptables`, `spark.databricks.pyspark.onlyAllowTrustedFilesystems`, `spark.databricks.pyspark.trustedFilesystems`, `spark.databricks.pyspark.pythonUdfsOnly`, `spark.databricks.acl.dfAclsEnabled`, `spark.databricks.acl.fileAccess.enabled`, `spark.databricks.acl.allowTransformUsing`, `spark.databricks.passthrough.enabled`, `spark.databricks.runtimeConfigAllowlist.enabled`, `spark.databricks.runtimeConfigAllowlist.extraConfs`, `spark.testing.databricks.runtimeConfigAllowlist.enabled`, `spark.databricks.sql.jdbc.enableLakeguardDriver` |
