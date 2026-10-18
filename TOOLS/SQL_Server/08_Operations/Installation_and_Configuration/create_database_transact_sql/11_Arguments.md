---
id: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration/create_database_transact_sql/11_Arguments"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE DATABASE - Arguments

[← Syntax](<10_Syntax.md>) · [Remarks →](<12_Remarks.md>) · section 11/20 of [CREATE DATABASE](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/20)** - Create database syntax for SQL Server and all SQL Database Engine platforms.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### *database_name*

The name of the new database. This name must be unique on the SQL Server and comply with the SQL Server rules for identifiers. For more information, see [Database identifiers](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-identifiers).

#### *collation_name*

Specifies the default collation for the database data. Specify `CATALOG_COLLATION` for system metadata, such as object identifiers.

Collation name can be either a Windows collation name or a SQL collation name. If not specified, the database is assigned the default collation, which is `SQL_Latin1_General_CP1_CI_AS`.

For more information about the Windows and SQL collation names, [COLLATE](https://learn.microsoft.com/en-us/sql/t-sql/statements/collations).

#### CATALOG_COLLATION

Specifies the default collation for the metadata catalog. The `CATALOG_COLLATION` argument is only available during database creation and can't be changed after creation.

By default, the metadata catalog for system object names is collated to `SQL_Latin1_General_CP1_CI_AS` collation. This is the default setting on Azure SQL Database if `CATALOG_COLLATION` is unspecified.

`DATABASE_DEFAULT` specifies that the metadata catalog used for system views and system tables be collated to match the collation for the database. If you desire that object identifiers in system metadata follow the same collation as data, you should create the database `WITH CATALOG_COLLATION = DATABASE_DEFAULT`.

- You might desire different collations for data and object identifiers. The following example creates the database with a case-sensitive collation for row data, but uses the default `SQL_Latin1_General_CP1_CI_AS` case-insensitive collation for object identifiers.

  ```sql
  CREATE DATABASE [different-collations] COLLATE SQL_Latin1_General_CP1_CS_AS;
  ```

- If you desire that both data and system metadata use the same collation, specify `WITH CATALOG_COLLATION = DATABASE_DEFAULT`. The following example creates the database with a case-sensitive collation, which is used for object identifiers.

  ```sql
  CREATE DATABASE [same-collations] COLLATE SQL_Latin1_General_CP1_CS_AS
      WITH CATALOG_COLLATION = DATABASE_DEFAULT;
  ```

<a id="backup_storage_redundancy--local--zone--geo"></a>

#### BACKUP_STORAGE_REDUNDANCY = {'LOCAL' | 'ZONE' | 'GEO' | 'GEOZONE' }

Specifies how the point-in-time restore and long-term retention backups for a database are replicated. Geo restore or ability to recover from regional outage is only available when database is created with `GEO` backup storage redundancy. Unless explicitly specified, databases created with T-SQL use geo-redundant backup storage.

Use `GEOZONE` for geo-zone redundant storage. Geo-zone redundant storage (GZRS) offers the highest level of protection against zone outages as well as regional outages for any workload.

To enforce data residency when you're creating a database by using T-SQL, use `LOCAL` or `ZONE` as input to the `BACKUP_STORAGE_REDUNDANCY` parameter.

When you create a database as a copy of another database with `AS COPY OF`, specifying options is supported and should be wrapped in parentheses. For example, `WITH (BACKUP_STORAGE_REDUNDANCY = 'LOCAL');`.

#### LEDGER = { ON | OFF }

When set to `ON`, it creates a ledger database, in which the integrity of all user data is protected. Only ledger tables can be created in a ledger database. The default is `OFF`. The value of the `LEDGER` option can't be changed once the database is created. For more information, see [Configure a ledger database](https://learn.microsoft.com/en-us/sql/relational-databases/security/ledger/ledger-how-to-configure-ledger-database).

#### MAXSIZE

Specifies the maximum size of the database. `MAXSIZE` must be valid for the specified `EDITION` (service tier).

Following are the supported `MAXSIZE` values and defaults (D) for the service tiers.

> **Note**
> The `MAXSIZE` argument doesn't apply to single databases in the Hyperscale service tier. Single Hyperscale tier databases grow as needed, up to 128 TB. The SQL Database service adds storage automatically - you don't need to set a maximum size.

**DTU model for single and pooled databases on a SQL Database server**

| `MAXSIZE` | Basic | S0-S2 | S3-S12 | P1-P6 | P11-P15 <sup>1</sup> |
| --- | --- | --- | --- | --- | --- |
| 100 MB | Yes | Yes | Yes | Yes | Yes |
| 500 MB | Yes | Yes | Yes | Yes | Yes |
| 1 GB | Yes | Yes | Yes | Yes | Yes |
| 2 GB | Yes (D) | Yes | Yes | Yes | Yes |
| 5 GB | N/A | Yes | Yes | Yes | Yes |
| 10 GB | N/A | Yes | Yes | Yes | Yes |
| 20 GB | N/A | Yes | Yes | Yes | Yes |
| 30 GB | N/A | Yes | Yes | Yes | Yes |
| 40 GB | N/A | Yes | Yes | Yes | Yes |
| 50 GB | N/A | Yes | Yes | Yes | Yes |
| 100 GB | N/A | Yes | Yes | Yes | Yes |
| 150 GB | N/A | Yes | Yes | Yes | Yes |
| 200 GB | N/A | Yes | Yes | Yes | Yes |
| 250 GB | N/A | Yes (D) | Yes (D) | Yes | Yes |
| 300 GB | N/A | N/A | Yes | Yes | Yes |
| 400 GB | N/A | N/A | Yes | Yes | Yes |
| 500 GB | N/A | N/A | Yes | Yes (D) | Yes |
| 750 GB | N/A | N/A | Yes | Yes | Yes |
| 1,024 GB | N/A | N/A | Yes | Yes | Yes (D) |
| From 1,024 GB up to 4,096 GB in increments of 256 GB | N/A | N/A | N/A | N/A | Yes |

<sup>1</sup> P11 and P15 allow `MAXSIZE` up to 4 TB with 1,024 GB being the default size. P11 and P15 can use up to 4 TB of included storage at no additional charge. In the Premium tier, `MAXSIZE` greater than 1 TB is currently available in the following regions: US East2, West US, US Gov Virginia, West Europe, Germany Central, South East Asia, Japan East, Australia East, Canada Central, and Canada East. For more information regarding resource limitations for the DTU model, see [Resource limits for single databases using the DTU purchasing model - Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/resource-limits-dtu-single-databases).

The `MAXSIZE` value for the DTU model, if specified, has to be a valid value shown in the previous table for the service tier specified.

For limits such as maximum data size and `tempdb` size in the vCore purchasing model, refer to the articles for [resource limits for single databases](https://learn.microsoft.com/en-us/azure/azure-sql/database/resource-limits-vcore-single-databases) or [resource limits for elastic pools](https://learn.microsoft.com/en-us/azure/azure-sql/database/resource-limits-vcore-elastic-pools).

If no `MAXSIZE` value is set when using the vCore model, the default is 32 GB. For more information on resource limitations for vCore model, see [vCore resource limits](https://learn.microsoft.com/en-us/azure/azure-sql/database/resource-limits-dtu-single-databases).

#### EDITION

Specifies the service tier of the database.

Single and pooled databases. The available values are: 'Basic', 'Standard', 'Premium', 'GeneralPurpose', 'BusinessCritical', and 'Hyperscale'.

The following rules apply to `MAXSIZE` and `EDITION` arguments:

- If `EDITION` is specified but `MAXSIZE` isn't specified, the default value for the edition is used. For example, if the `EDITION` is set to Standard, and the `MAXSIZE` isn't specified, then the MAX`SIZE is automatically set to 250 MB.

- If neither `MAXSIZE` nor `EDITION` is specified, the `EDITION` is set to 'GeneralPurpose', and `MAXSIZE` is set to 32 GB.

#### SERVICE_OBJECTIVE

Specifies the compute size and service objective.

- For DTU purchasing model: `S0`, `S1`, `S2`, `S3`, `S4`, `S6`, `S7`, `S9`, `S12`, `P1`, `P2`, `P4`, `P6`, `P11`, `P15`

- For the latest vCore purchasing model, choose the tier and provide the number of vCores from a preset list of values, where the number of vCores is `n`. Refer to the [resource limits for single databases](https://learn.microsoft.com/en-us/azure/azure-sql/database/resource-limits-vcore-single-databases) or [resource limits for elastic pools](https://learn.microsoft.com/en-us/azure/azure-sql/database/resource-limits-vcore-elastic-pools).

  - For example:
    - `GP_Gen5_8` for General Purpose, provisioned compute, Standard-series (Gen5), 8 vCores.
    - `GP_S_Gen5_8` for General Purpose, serverless compute, Standard-series (Gen5), 8 vCores.
    - `HS_Gen5_8` for Hyperscale, provisioned compute, Standard-series (Gen5), 8 vCores.
    - `HS_S_Gen5_8` for Hyperscale, serverless compute, Standard-series (Gen5), 8 vCores.

For service objective descriptions and more information about the size, editions, and the service objectives combinations, see [Azure SQL Database Service Tiers](https://learn.microsoft.com/en-us/azure/sql-database/sql-database-service-tiers). If the specified `SERVICE_OBJECTIVE` isn't supported by the `EDITION`, you receive an error. To change the `SERVICE_OBJECTIVE` value from one tier to another (for example from S1 to P1), you must also change the `EDITION` value. Support for PRS service objectives has been removed.

#### ELASTIC_POOL (name = <elastic_pool_name>)

**Applies to:** Single and pooled databases only. Doesn't apply to databases in the Hyperscale service tier.

To create a new database in an elastic database pool, set the `SERVICE_OBJECTIVE` of the database to `ELASTIC_POOL` and provide the name of the pool. For more information, see [Elastic pools help you manage and scale multiple databases in Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/elastic-pool-overview).

#### AS COPY OF [ source_server_name. ] *source_database_name*

**Applies to:** Single and pooled databases only.

Use `AS COPY OF` to copy a database to the same or a different SQL Database server.

When creating a database as a copy of another database with `AS COPY OF`, specifying options is supported and should be wrapped in parentheses. For example, `WITH (BACKUP_STORAGE_REDUNDANCY = 'LOCAL');`.

- *source_server_name*

  The name of the SQL Database server where the source database is located. This parameter is optional when the source database and the destination database are to be located on the same SQL Database server.

  > **Note**
  > The `AS COPY OF` argument doesn't support the fully qualified unique domain names. In other words, if your server's fully qualified domain name is `serverName.database.windows.net`, use only `serverName` during database copy.

- *source_database_name*

  The name of the database that is to be copied.
