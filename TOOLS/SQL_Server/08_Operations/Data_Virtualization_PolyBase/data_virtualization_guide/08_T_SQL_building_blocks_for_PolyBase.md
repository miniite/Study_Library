---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/data_virtualization_guide/08_T_SQL_building_blocks_for_PolyBase"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect, query, and export data with PolyBase - T-SQL building blocks for PolyBase - When do you need CREATE MASTER KEY?

[← T-SQL building blocks for PolyBase](<07_T_SQL_building_blocks_for_PolyBase.md>) · [T-SQL building blocks for PolyBase - Remote data access with OPENROWSET and external tables →](<09_T_SQL_building_blocks_for_PolyBase.md>) · section 8/13 of [Connect, query, and export data with PolyBase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/13)** - Guide to PolyBase and data virtualization across SQL Server, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Microsoft Fabric. Describes feature availability, connection methods, how to choose between OPENROWSET, external tables, and BULK INSERT, type mapping, and quick start examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A database master key (DMK) is created using `CREATE MASTER KEY` syntax. The DMK encrypts the secrets stored inside database scoped credentials. It's required only when the credential contains a secret value, that is, when it stores a password, token, or access key.

- **DMK is required** (credential stores a secret):

  | Authentication type | `IDENTITY` value | Has secret | DMK |
  | --- | --- | :---: | :---: |
  | SAS token | `'SHARED ACCESS SIGNATURE'` | Yes | Required |
  | S3 access key | `'S3 ACCESS KEY'` | Yes | Required |
  | SQL login / basic authentication | `'<username>'` | Yes | Required |
  | Storage account access key | `'<storage_account_name>'` | Yes | Required |

  

  - A SAS token credential uses `IDENTITY = 'SHARED ACCESS SIGNATURE'` and stores a secret value, so it requires a database master key.
  - An S3 access key credential uses `IDENTITY = 'S3 ACCESS KEY'` and stores a secret value, so it requires a database master key.
    - A SQL login or basic authentication credential uses `IDENTITY = '<username>'` and stores a secret value, so it requires a database master key.
  - A storage account access key credential uses `IDENTITY = '<storage_account_name>'` and stores a secret value, so it requires a database master key.

- **DMK is not required** (no secret stored):

  | Authentication type | `IDENTITY` value | Has secret | DMK |
  | --- | --- | :---: | :---: |
  | Managed Identity | `'Managed Identity'` | No | Not required |
  | Microsoft Entra ID | `'User Identity'` or `'Managed Identity'` | No | Not required |

  

  - A Managed Identity credential uses `IDENTITY = 'Managed Identity'` and stores no secret, so it doesn't require a database master key.
  - A Microsoft Entra ID credential uses `IDENTITY = 'User Identity'` or `IDENTITY = 'Managed Identity'` and stores no secret, so it doesn't require a database master key.

> **Tip**
> If your `CREATE DATABASE SCOPED CREDENTIAL` statement doesn't include a secret, you don't need a DMK. Managed Identity and Microsoft Entra ID authentication delegate trust to the platform. The database doesn't store passwords or tokens.

**Examples**:

In this example query, the DMK is required (Credential stores a SAS token).

```sql
CREATE MASTER KEY ENCRYPTION BY PASSWORD = '<password>';

CREATE DATABASE SCOPED CREDENTIAL SasCred
WITH IDENTITY = 'SHARED ACCESS SIGNATURE',
     SECRET = '<your_SAS_token>';
```

In this example query, the DMK isn't required (Managed Identity, no secret).

```sql
CREATE DATABASE SCOPED CREDENTIAL ManagedIdentityCred
WITH IDENTITY = 'Managed Identity';
```

In this example query, the DMK isn't required (Microsoft Entra pass-through, no secret).

```sql
CREATE DATABASE SCOPED CREDENTIAL EntraIdCred
WITH IDENTITY = 'User Identity';
```
