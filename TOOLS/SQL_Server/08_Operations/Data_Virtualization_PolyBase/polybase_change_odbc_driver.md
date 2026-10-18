---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_change_odbc_driver"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-change-odbc-driver"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Change the SQL Server driver version for PolyBase

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-change-odbc-driver)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to change the SQL Server driver version for PolyBase.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-change-odbc-driver](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-change-odbc-driver); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) SQL Server 2025 (17.x) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This article describes how to change the SQL Server driver version for PolyBase.

When using `sqlserver` as a provider, PolyBase uses the Microsoft ODBC Driver for SQL Server installed with the product. Starting in SQL Server 2025 (17.x), two versions of the driver are installed: ODBC version 18 (the default), and ODBC version 17.

You should always use the latest driver. However, to ensure compatibility with previous editions, older ODBC versions can also be used.

For more information about which driver version supports which SQL Server version, see [System requirements, installation, and driver files](https://learn.microsoft.com/en-us/sql/connect/odbc/windows/system-requirements-installation-and-driver-files).

## Change the version of the ODBC driver

To use Microsoft ODBC Driver version 17 with PolyBase, you must update the `PolyBase ODBC Driver for SQL Server.ini` file to specify which version of ODBC you want to use.

| Operating system | Location |
| --- | --- |
| Windows | *\<SQL Server installation Folder>\binn\PolyBase\ODBC Drivers* |
| Linux | `/var/opt/mssql/binn/Polybase/ODBC Drivers` |

Change the following setup lines from:

```ini
Driver=PolyBase ODBC Driver for SQL Server\18.5.1.1\msodbcsql18.dll
Setup=PolyBase ODBC Driver for SQL Server\18.5.1.1\msodbcsql18.dll
```

To:

```ini
Driver=PolyBase ODBC Driver for SQL Server\17.10.6.1\msodbcsql17.dll
Setup=PolyBase ODBC Driver for SQL Server\17.10.6.1\msodbcsql17.dll
```

## Restart SQL Server

After changing the INI file, you need to restart both PolyBase services:

- SQL Server PolyBase Data Movement
- SQL Server PolyBase Engine

On Linux, you can run the following command:

```bash
sudo systemctl restart mssql-server
```

## Related content

- [Get started with PolyBase in SQL Server 2022](<polybase_get_started/_index.md>)
- [Monitor and troubleshoot PolyBase](<polybase_troubleshooting/_index.md>)
- [PolyBase configuration and security for Hadoop](<polybase_configuration.md>)
