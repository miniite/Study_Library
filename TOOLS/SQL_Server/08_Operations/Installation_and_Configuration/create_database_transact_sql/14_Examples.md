---
id: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration/create_database_transact_sql/14_Examples"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE DATABASE - Examples

[← Database copies](<13_Database_copies.md>) · [Related content →](<15_Related_content.md>) · section 14/20 of [CREATE DATABASE](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/20)** - Create database syntax for SQL Server and all SQL Database Engine platforms.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Basic example

A basic example for creating a database.

```sql
CREATE DATABASE TestDB1;
```

### Basic example with edition

A basic example for creating a general purpose database.

```sql
CREATE DATABASE TestDB2
    (EDITION = 'GeneralPurpose');
```

### Example with additional options

An example using multiple options.

```sql
CREATE DATABASE hito
COLLATE Japanese_Bushu_Kakusu_100_CS_AS_KS_WS
( MAXSIZE = 500 MB, EDITION = 'GeneralPurpose', SERVICE_OBJECTIVE = 'GP_Gen5_8' ) ;
```

### Create a database copy

An example creating a copy of a database.

**Applies to:** Single and pooled databases only.

```sql
CREATE DATABASE escuela
    AS COPY OF school;
```

### Create a database in an elastic pool

Creates new database in pool named S3M100:

**Applies to:** Single and pooled databases only.

```sql
CREATE DATABASE db1
    (SERVICE_OBJECTIVE = ELASTIC_POOL (NAME = S3M100));
```

### Create a copy of a database on another logical server

The following example creates a copy of the `db_original` database named `db_copy` in the General Purpose service objective for a single database. This is true regardless of whether `db_original` is in an elastic pool or a compute size (service objective) for a single database.

**Applies to:** Single and pooled databases only.

```sql
CREATE DATABASE db_copy
    AS COPY OF <database>.db_original
    (EDITION = 'GeneralPurpose', SERVICE_OBJECTIVE = 'GP_Gen5_8');
```

The following example creates a copy of the `db_original` database, named `db_copy` in an elastic pool named `ep1`. This is true regardless of whether `db_original` is in an elastic pool or a compute size (service objective) for a single database. If `db_original` is in an elastic pool with a different name, then `db_copy` is still created in `ep1`.

**Applies to:** Single and pooled databases only.

```sql
CREATE DATABASE db_copy
    AS COPY OF <database>.db_original
    (SERVICE_OBJECTIVE = ELASTIC_POOL (NAME = ep1));
```

### Create database with specified catalog collation value

The following example sets the catalog collation to `DATABASE_DEFAULT` during database creation, which sets the catalog collation to be the same as the database collation.

```sql
CREATE DATABASE TestDB3 COLLATE Japanese_XJIS_140 (MAXSIZE = 100 MB, EDITION = 'Basic')
  WITH CATALOG_COLLATION = DATABASE_DEFAULT;
```

### Create database using zone-redundancy for backups

The following example sets zone-redundancy for database backups. Both point-in-time restore backups and long-term retention backups (if configured) use the same backup storage redundancy.

```sql
CREATE DATABASE test_zone_redundancy
  WITH BACKUP_STORAGE_REDUNDANCY = 'ZONE';
```

### Create a ledger database

```sql
CREATE DATABASE MyLedgerDB (EDITION = 'GeneralPurpose')
    WITH LEDGER = ON;
```

### Create as copy of a database while changing options

The following example sets different options for the new copy of a database, including a different service tier and backup storage redundancy settings. By default, the database copy is created with the same settings as the source database.

```sql
CREATE DATABASE copy_testdb
AS COPY OF [test_db]
  (EDITION = 'GeneralPurpose', SERVICE_OBJECTIVE = 'GP_Gen5_8')
  WITH (BACKUP_STORAGE_REDUNDANCY = 'LOCAL');
```
