---
id: "TOOLS/Databricks/MS_Learn/18_Compute/configure/10_Advanced_settings"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/configure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute configuration reference - Advanced settings

[← Tags](<09_Tags.md>) · [overview ↑](<_index.md>) · section 10/10 of [Compute configuration reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/10)** - Learn about the compute configuration settings available in Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/configure](https://learn.microsoft.com/en-us/azure/databricks/compute/configure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following settings appear under the **Advanced** section of the simple form compute UI:

- [Access modes](#access-modes)
- [Dependency mode](#dependency-mode)
- [Azure capacity reservation group](#azure-capacity-reservation-group)
- [Enable autoscaling local storage](#enable-autoscaling-local-storage)
- [Local disk encryption](#local-disk-encryption)
- [Spark configuration](#spark-configuration)
- [Compute log delivery](#compute-log-delivery)
- [SSH access to compute](#ssh-access-to-compute)
- [Environment variables](#environment-variables)

### Access modes

Access mode is a security feature that determines who can use the compute resource and the data they can access using the compute resource. Every compute resource in Azure Databricks has an access mode. Access mode settings are found under the **Advanced** section of the simple form compute UI.

Access mode selection is **Auto** by default, meaning the access mode is automatically chosen for you based on your selected Databricks Runtime. Auto defaults to **Standard** unless a machine learning runtime, a GPU instance type, or a Databricks Runtime lower than 14.3 is selected, in which case **Dedicated** is used.

Databricks recommends that you use standard access mode unless your required functionality is not supported.

| Access Mode | Description | Supported Languages |
| --- | --- | --- |
| Standard | Can be used by multiple users with data isolation among users. | Python, SQL, Scala |
| Dedicated | Can be assigned to and used by a single user or group. | Python, SQL, Scala, R |

For detailed information about the functionality support for each of these access modes, see [Standard compute requirements and limitations](<../standard_limitations/_index.md>) and [Dedicated compute requirements and limitations](<../dedicated_limitations.md>).

Note

In Databricks Runtime 13.3 LTS and above, init scripts and libraries are supported by all access modes. Requirements and levels of support vary. See [Where can init scripts be installed?](<../init_scripts.md#compatibility>) and [Compute-scoped libraries](<../libraries/_index.md>).

### Dependency mode

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Dependency mode determines how you manage libraries on the compute. It's found under the **Dependencies** tab of the **Advanced** section, and applies to standard access mode compute on Databricks Runtime 19 and above.

Dependency mode selection is **Auto** by default, meaning Azure Databricks chooses the mode based on the compute configuration. Select **Manual** to set the mode yourself.

| Dependency mode | Description |
| --- | --- |
| Environments | Manage dependencies at the workload level using base environments. |
| Cluster libraries | The classic behavior. Install dependencies on the compute using compute-scoped libraries, init scripts, or Docker. |

For details, see [Manage dependencies using environments](<../environments_mode/_index.md>).

### Azure capacity reservation group

An [Azure On-Demand Capacity Reservation](https://learn.microsoft.com/en-us/azure/virtual-machines/capacity-reservation-overview) reserves compute capacity for a specific VM type in a region so that the capacity is available when your workload launches. This helps guarantee capacity for constrained VM types, including GPUs, that might otherwise fail to launch because of Azure stockouts.

To launch classic compute against a capacity reservation, set the `capacity_reservation_group` field in `azure_attributes` to the resource ID of your Azure Capacity Reservation Group when you create or edit a cluster. You provide the group, and Azure selects a matching reservation within it. See [Associate a VM to a capacity reservation group](https://learn.microsoft.com/en-us/azure/virtual-machines/capacity-reservation-associate-vm) in the Azure documentation.

Note

This field is available only through the Clusters [Create](https://docs.databricks.com/api/workspace/clusters/create) and [Edit](https://docs.databricks.com/api/workspace/clusters/edit) API and the Azure Databricks SDKs. It is not available in the compute UI. To set a capacity reservation group on an instance pool, see [Azure capacity reservation group](<../pools.md#azure-capacity-reservation-group>).

Set the field to the fully qualified resource ID of the capacity reservation group. The compute must use on-demand instances:

```json
{
  "azure_attributes": {
    "availability": "ON_DEMAND_AZURE",
    "capacity_reservation_group": "/subscriptions/<subscription-id>/resourceGroups/<resource-group>/providers/Microsoft.Compute/capacityReservationGroups/<capacity-reservation-group>"
  }
}
```

Before you use a capacity reservation group, grant the `databricks-login-prod` Enterprise Application these Azure role-based access control (RBAC) actions on the group:

- `Microsoft.Compute/capacityReservationGroups/read`
- `Microsoft.Compute/capacityReservationGroups/deploy/action`
- `Microsoft.Compute/capacityReservationGroups/capacityReservations/read`
- `Microsoft.Compute/capacityReservationGroups/capacityReservations/deploy/action`

The following requirements and limitations apply:

- Your workspace must be [deployed in your own virtual network](<../../26_Security_compliance/vnet_inject/_index.md>). Capacity reservation groups are not supported on workspaces that use the default Azure Databricks-managed virtual network.
- Compute must use on-demand instances. You cannot use a capacity reservation group with [spot instances](#spot-instances).
- For details about creating a capacity reservation and the supported VM sizes and zones, see the [Azure capacity reservation documentation](https://learn.microsoft.com/en-us/azure/virtual-machines/capacity-reservation-overview).

### Enable autoscaling local storage

It can often be difficult to estimate how much disk space a particular job will take. To save you
from having to estimate how many gigabytes of managed disk to attach to your compute at creation
time, Azure Databricks automatically enables autoscaling local storage on all Azure Databricks compute.

With autoscaling local storage, Azure Databricks monitors the amount of free disk space available on your
compute's Spark workers. If a worker begins to run too low on disk, Databricks automatically
attaches a new managed disk to the worker before it runs out of disk space. Disks are attached up to
a limit of 5 TB of total disk space per virtual machine (including the virtual machine's initial
local storage).

The managed disks attached to a virtual machine are detached only when the virtual machine is
returned to Azure. That is, managed disks are never detached from a virtual machine as long as they are
part of a running compute. To scale down managed disk usage, Azure Databricks recommends using this
feature in compute configured with [autoscaling compute](#autoscaling) or [automatic termination](<../clusters_manage/_index.md>).

### Local disk encryption

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Some instance types you use to run compute may have locally attached disks. Azure Databricks may store shuffle data or ephemeral data on these locally attached disks. To ensure that all data at rest is encrypted for all storage types, including shuffle data that is stored temporarily on your compute resource's local disks, you can enable local disk encryption.

Important

Your workloads may run more slowly because of the performance impact of reading and writing encrypted data to and from local volumes.

When local disk encryption is enabled, Azure Databricks generates an encryption key locally that is unique to each compute node and is used to encrypt all data stored on local disks. The scope of the key is local to each compute node and is destroyed along with the compute node itself. During its lifetime, the key resides in memory for encryption and decryption and is stored encrypted on the disk.

To enable local disk encryption, you must use the [Clusters API](https://docs.databricks.com/api/workspace/clusters). During compute creation or edit, set `enable_local_disk_encryption` to `true`.

### Spark configuration

To fine-tune Spark jobs, you can provide custom [Spark configuration properties](https://spark.apache.org/docs/latest/configuration.html).

Note

In [standard access mode](<../standard_limitations/_index.md>) on Databricks Runtime 19 and above, certain Spark configuration properties are restricted. Creating or editing a cluster that sets a restricted property fails with an error. See [Spark configuration limitations](<../standard_limitations/03_Spark_configuration_limitations.md#spark-configuration-limitations>).

1. On the compute configuration page, click the **Advanced** toggle.
2. Click the **Spark** tab.

   ![Spark configuration](<../../_media/spark_config_d5787f_c0cda3.png>)
3. In **Spark config**, enter the configuration properties as one key-value pair per line.

When you configure compute using the [Clusters API](https://docs.databricks.com/api/workspace/clusters), set Spark properties in the `spark_conf` field in the [create cluster API](https://docs.databricks.com/api/workspace/clusters/create) or [Update cluster API](https://docs.databricks.com/api/workspace/clusters/edit).

To enforce Spark configurations on compute, workspace admins can use [compute policies](<../../25_Administration/policies/_index.md>).

#### Retrieve a Spark configuration property from a secret

Databricks recommends storing sensitive information, such as passwords, in a [secret](<../../26_Security_compliance/secrets/_index.md>) instead of plaintext. To reference a secret in the Spark configuration, use the following syntax:

```ini
spark.<property-name> {{secrets/<scope-name>/<secret-name>}}
```

For example, to set a Spark configuration property called `password` to the value of the secret stored in `secrets/acme_app/password`:

```ini
spark.password {{secrets/acme-app/password}}
```

For more information, see [Manage secrets](<../../26_Security_compliance/secrets/_index.md>).

### Compute log delivery

When you create all-purpose or jobs compute, you can specify a location for cluster logs, including logs from the Spark driver, worker nodes, and events. Logs are delivered every five minutes and archived hourly in your selected destination. Databricks continues delivering logs until the compute resource is terminated.

You can store logs in one of the following locations:

- Volumes (recommended): Stores logs in a Unity Catalog volume path. This is the recommended and most secure option when using Unity Catalog-enabled compute resources.

- DBFS (legacy): Stores logs in the Databricks File System (DBFS) path. This option is only available if DBFS root and mounts are not disabled for the workspace. See [Disable access to DBFS root and mounts in your existing Azure Databricks workspace](<../../06_Data_guides/disable_dbfs_root_mounts/_index.md>).

To configure the log delivery location:

1. On the compute page, click the **Advanced** toggle.
2. Click the **Logging** tab.
3. Select a destination type.
4. Enter the **Log path**.

To store the logs, Databricks creates a subfolder in your chosen log path named after the compute's `cluster_id`.

For example, if the specified log path is `/Volumes/catalog/schema/volume`, logs for `06308418893214` are delivered to
`/Volumes/catalog/schema/volume/06308418893214`.

Note

Delivering logs to a volume is supported only on Unity Catalog-enabled compute with **Standard** access mode or **Dedicated** access mode assigned to a user. It's not supported with **Dedicated** access mode assigned to a group. If you select a volume as the path, verify that the compute's owner or the user assigned to it has the `READ VOLUME` and `WRITE VOLUME` permissions on the volume. See [Privileges for Unity Catalog volumes](<../../06_Data_guides/privileges.md>).

### SSH access to compute

For security reasons, in Azure Databricks the SSH port is closed by default. If you want to enable SSH access to your Spark clusters, see [SSH to the driver node](https://kb.databricks.com/clusters/azure-ssh-cluster-driver-node).

Note

SSH can be enabled only if your workspace is deployed in your own [Azure virtual network](<../../26_Security_compliance/vnet_inject/_index.md>).

### Environment variables

Configure custom environment variables that you can access from [init scripts](<../init_scripts.md>) running on the compute resource. Databricks also provides predefined [environment variables](<../environment_variables.md>) that you can use in init scripts. You cannot override these predefined environment variables.

Note

In [standard access mode](<../standard_limitations/_index.md>) on Databricks Runtime 19 and above, only a predefined set of environment variables is available to the Spark engine and init scripts. Other variables that you set on a cluster remain available to your user code, including UDFs. See [Environment variable limitations](<../standard_limitations/01_Current_standard_compute_limitatio.md#environment-variable-limitations>).

1. On the compute configuration page, click **Advanced**.
2. Click the **Spark** tab.
3. Set the environment variables in the **Environment variables** field.

   ![Environment Variables field](<../../_media/environment_variables_8143b8_794a1e.png>)

You can also set environment variables using the `spark_env_vars` field in the [Create cluster API](https://docs.databricks.com/api/workspace/clusters/create) or [Update cluster API](https://docs.databricks.com/api/workspace/clusters/edit).
