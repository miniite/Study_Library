---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_linux_setup/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-linux-setup"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Install PolyBase on Linux - Prerequisites

[← overview](<_index.md>) · [Install PolyBase →](<02_Install_PolyBase.md>) · section 1/4 of [Install PolyBase on Linux](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to install SQL Server PolyBase on Linux. PolyBase enables you to run external queries against remote data sources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-linux-setup](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-linux-setup); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you install PolyBase, first [install SQL Server](https://learn.microsoft.com/en-us/sql/linux/sql-server-linux-setup#platforms). This step configures the keys and repositories that you use when installing the `mssql-server-polybase` and `mssql-server-polybase-hadoop` packages.

## Support for ODBC data sources

**Applies to**: SQL Server 2025 (17.x)

In SQL Server 2025 (17.x) and later versions, PolyBase supports ODBC data sources on Linux. ODBC data source support for Linux requires the .NET runtime, which is automatically downloaded and installed during PolyBase setup. Internet access is required during the installation.

## Limitations

The hostname where SQL Server is installed has a maximum length of 15 characters.

PolyBase isn't supported on SQL Server 2017 (14.x) for Linux.

Scale-out for PolyBase on Linux isn't currently available.

Hadoop isn't supported on SQL Server 2022 (16.x) and later versions.
