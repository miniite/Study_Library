---
id: "TOOLS/Databricks/MS_Learn/18_Compute/environment_variables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/init-scripts/environment-variables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set and use environment variables with init scripts

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/init-scripts/environment-variables)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about how init script events are logged on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/init-scripts/environment-variables](https://learn.microsoft.com/en-us/azure/databricks/init-scripts/environment-variables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Init scripts have access to the environment variables present on a cluster.

Note

This page describes environment variables for init scripts on classic compute. To pass environment variables to application code in serverless Lakeflow Jobs tasks, see [Configure environment variables for serverless jobs](<../07_Data_Engineering/environment_variables/_index.md>).

Note

In [standard access mode](<standard_limitations/_index.md>) on Databricks Runtime 19 and above, only a predefined set of environment variables is available to init scripts. Other variables that you set on a cluster remain available to your user code, including UDFs, but aren't available to init scripts. See [Environment variable limitations](<standard_limitations/01_Current_standard_compute_limitatio.md#environment-variable-limitations>).

## Default environment variables

Azure Databricks sets many default variables that can be useful in init script logic. Cluster-scoped and global init scripts support the following environment variables:

- `DB_CLUSTER_ID`: the ID of the cluster on which the script is running. See the [Clusters API](https://docs.databricks.com/api/workspace/clusters).
- `DB_CONTAINER_IP`: the private IP address of the container in which Spark runs. The init script is run inside this container. See the [Clusters API](https://docs.databricks.com/api/workspace/clusters).
- `DB_IS_DRIVER`: whether the script is running on a driver node.
- `DB_DRIVER_IP`: the IP address of the driver node.
- `DB_INSTANCE_TYPE`: the instance type of the host VM.
- `DB_CLUSTER_NAME`: the name of the cluster the script is executing on.
- `DB_IS_JOB_CLUSTER`: whether the cluster was created to run a job. See [Configure compute for jobs](<../07_Data_Engineering/compute.md>).

You cannot override these predefined environment variables.

## Set custom environment variables

Custom environment variables that you can access from [init scripts](<init_scripts.md>) running on the compute resource can be set in the Spark config. See [Environment variables](<configure/_index.md>).

You can also set environment variables using the `spark_env_vars` field in the [Create cluster API](https://docs.databricks.com/api/workspace/clusters/create) or [Update cluster API](https://docs.databricks.com/api/workspace/clusters/edit).

## Use environment variables

The following example uses a default environment variable to run part of a script only on a driver node:

```bash
echo $DB_IS_DRIVER
if [[ $DB_IS_DRIVER = "TRUE" ]]; then
  <run this part only on driver>
else
  <run this part only on workers>
fi
<run this part on both driver and workers>
```

## Secrets in init scripts

You can use any valid variable name when you reference a secret. Access to secrets referenced in environment variables is determined by the permissions of the user who configured the cluster. Secrets stored in environment variables are accessible by all users of the cluster, but are redacted from plaintext display.

See [Use a secret in a Spark configuration property or environment variable](<../26_Security_compliance/secrets_spark_conf_env_var.md>).
