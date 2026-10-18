---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/database_objects"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/database-objects/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Database objects in Azure Databricks

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/database-objects/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about database objects including catalogs, schemas, tables, volumes, and views in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/database-objects/](https://learn.microsoft.com/en-us/azure/databricks/database-objects/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks uses two primary securable objects to store and access data.

- **Tables** govern access to tabular data.
- **Volumes** govern access to non-tabular data.

This article describes how these database objects relate to catalogs, schemas, views, and other database objects in Azure Databricks. This article also provides a high-level introduction to how database objects work in the context of the overall platform architecture.

## What are database objects in Azure Databricks?

Database objects are entities that help you organize, access, and govern data. Azure Databricks uses a three-tier hierarchy to organize database objects:

1. **Catalog**: The top level container, contains schemas. See [What are catalogs in Azure Databricks?](<catalogs.md>).
2. **Schema** or database: Contains data objects. See [What are schemas in Azure Databricks?](<schemas.md>).
3. Data objects that can be contained in a schema:
   - **Volume**: a logical volume of non-tabular data in cloud object storage. See [What are Unity Catalog volumes?](<volumes/_index.md>).
   - **Table**: a collection of data organized by rows and columns. See [Azure Databricks tables](<../21_Tables/tables.md>).
   - **View**: a saved query against one or more tables. See [What is a view?](<views.md>).
   - **Function**: saved logic that returns a scalar value or set of rows. See [SQL and Python user-defined functions (UDFs) in Unity Catalog](<../23_Developers/unity_catalog/_index.md>).
   - **Model**: a machine learning model packaged with MLflow. See [Manage model lifecycle in Unity Catalog](<../15_Machine_learning/manage_model_lifecycle/_index.md>).

![Unity Catalog object model diagram](<../_media/object_hierarchy_data_objects_4d0311_b59859.png>)

Catalogs are registered in a metastore that is managed at the account level. Only admins interact directly with the metastore. See [Metastore](<../27_Unity_Catalog/securable_objects/02_Metastore.md#metastore>).

Azure Databricks provides additional assets for working with data, all of which are governable using workspace-level access controls or Unity Catalog, the Databricks data governance solution:

- Workspace-level data assets, like notebooks, jobs, and queries.
- Unity Catalog securable objects like storage credentials and OpenSharing shares, which primarily control access to storage or secure sharing.

For more information, see [Database objects vs. workspace securable data assets](#workspace-objects) and [Unity Catalog securable credentials and infrastructure](#other-uc-securables).

## Managing access to database objects using Unity Catalog

You can grant and revoke access to database objects at any level in the hierarchy, including the metastore itself. Access to an object implicitly grants the same access to all children of that object, unless access is revoked.

You can use typical ANSI SQL commands to grant and revoke access to objects in Unity Catalog. You can also use Catalog Explorer for UI-driven management of data object privileges.

For more information about securing objects in Unity Catalog, see [Securable objects in Unity Catalog](<../27_Unity_Catalog/privileges_reference/_index.md>).

### Default object permissions in Unity Catalog

Depending on how your workspace was created and enabled for Unity Catalog, your users may have default permissions on automatically provisioned catalogs, including either the `main` catalog or the *workspace catalog* (`<workspace-name>`). For more information, see [Workspace catalog privileges](<../27_Unity_Catalog/manage_privileges/_index.md>).

If your workspace was enabled for Unity Catalog manually, it includes a default schema named `default` in the `main` catalog that is accessible to all users in your workspace. If your workspace was enabled for Unity Catalog automatically and includes a `<workspace-name>` catalog, that catalog contains a schema named `default` that is accessible to all users in your workspace.

## Database objects vs. workspace securable data assets

Azure Databricks allows you to manage multiple data engineering, analytics, ML, and AI assets alongside your database objects. You do not register these data assets in Unity Catalog. Instead, these assets are managed at the workspace level, using control lists to govern permissions. These data assets include the following:

- Notebooks
- Dashboards
- Jobs
- Pipelines
- Workspace files
- SQL queries
- Experiments

Most data assets contain logic that interacts with database objects to query data, use functions, register models, or other common tasks. To learn more about securing workspace data assets, see [Access control lists](<../26_Security_compliance/access_control/_index.md>).

Note

Access to compute is governed by access control lists. You configure compute with an access mode and can add additional cloud permissions, which control how users can access data. Databricks recommends using compute policies and restricting cluster creation privileges as a data governance best practice. See [Access modes](<../18_Compute/configure/_index.md>).

## Unity Catalog securable credentials and infrastructure

Unity Catalog manages access to cloud object storage, data sharing, and query federation using securable objects registered at the metastore level. The following are brief descriptions of these non-data securable objects.

### Connecting Unity Catalog to cloud object storage

You must define storage credentials and external locations in order to create a new managed storage location or to register external tables or external volumes. These securable objects are registered in Unity Catalog:

- **Storage credential**: A long-term cloud credential that provides access to cloud storage.
- **External location**: A reference to a cloud object storage path accessible using the paired storage credential.

See [Connect to cloud object storage using Unity Catalog](<cloud_storage/_index.md>).

### OpenSharing

Azure Databricks registers the following OpenSharing securable objects in Unity Catalog:

- **Share**: A read-only collection of tables, volumes, and other data assets.
- **Provider**: The organization or entity that shares data. In the Databricks-to-Databricks sharing model, the provider is registered in the recipient's Unity Catalog metastore as a unique entity identified by its metastore ID.
- **Recipient**: The entity that receives shares from a provider. In the Databricks-to-Databricks sharing model, the recipient is identified to the provider by their unique metastore ID.

See [What is OpenSharing?](<../10_Data_sharing/opensharing/_index.md>).

### Lakehouse Federation

Lakehouse Federation allows you to create foreign catalogs to provide read-only access to data residing in other systems such as PostgreSQL, MySQL, and Snowflake. You must define a connection to the external system in order to create foreign catalogs.

**Connection**: A Unity Catalog securable object specifies a path and credentials for accessing an external database system in a Lakehouse Federation scenario.

See [Connect to external databases and catalogs](<query_federation.md>).

## Managed storage locations for managed volumes and tables

When you create tables and volumes in Azure Databricks, you have the choice of making them *managed* or *external*. Unity Catalog manages access to external tables and volumes from Azure Databricks but doesn't control underlying files or fully manage the storage location of those files. Managed tables and volumes, on the other hand, are fully managed by Unity Catalog and are stored in a *managed storage location* that is associated with the containing schema. See [Specify a managed storage location in Unity Catalog](<managed_storage.md>).

Databricks recommends managed volumes and managed tables for most workloads, because they simplify configuration, optimization, and governance.

## Unity Catalog vs. legacy Hive metastore

Databricks recommends using Unity Catalog for registering and governing all database objects, but also provides legacy support for Hive metastore for managing schemas, tables, views, and functions.

If you are interacting with database objects registered using Hive metastore, see [Database objects in the legacy Hive metastore](<hive_metastore/_index.md>).
