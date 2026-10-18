---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_configure_odbc_generic/01_Prerequisites_Install_the_ODBC_dri"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-odbc-generic"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure PolyBase to access external data with ODBC generic types - Prerequisites + Install the ODBC driver

[← overview](<_index.md>) · [Create dependent objects in SQL Server →](<02_Create_dependent_objects_in_SQL_Se.md>) · section 1/3 of [Configure PolyBase to access external data with ODBC generic types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - PolyBase in SQL Server allows you to connect to compatible data sources through the ODBC connector. Install the ODBC driver and create external tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-odbc-generic](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-configure-odbc-generic); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

> **Note**
> In SQL Server 2022 (16.x) and previous versions, this feature requires SQL Server on Windows.

- PolyBase must be installed and enabled for your SQL Server instance [PolyBase installation](<../polybase_installation/_index.md>).

- Before creating a database scoped credential, you must create a [master key](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-master-key-transact-sql).

Follow the installation instructions for your operating system.

SQL Server 2025 (17.x) defaults to Microsoft ODBC Driver version 18 for SQL Server, for PolyBase `sqlserver` data sources. This driver supports TDS 8.0 and includes various updates, features, and some breaking changes. To use TDS 8.0, you must use a new encryption option, and install a trusted certificate on your server.

For more information about Microsoft ODBC Driver version 18 for SQL Server, see:

- [Download ODBC Driver for SQL Server](https://learn.microsoft.com/en-us/sql/connect/odbc/download-odbc-driver-for-sql-server)
- [ODBC Driver 18.0 for SQL Server Released | Microsoft Community Hub](https://techcommunity.microsoft.com/blog/sqlserver/odbc-driver-18-0-for-sql-server-released/3169228)

For more information about SQL Server TDS 8.0 support, see [TDS 8.0](https://learn.microsoft.com/en-us/sql/relational-databases/security/networking/tds-8).

**Windows**

Download and install the ODBC driver of the data source you want to connect to on each of the PolyBase nodes. Once the driver is properly installed, you can view and test the driver from the **ODBC Data Source Administrator**.

![Screenshot of PolyBase scale-out groups.](<../../../_media/polybase_odbc_admin_7ee0a4.png>)

In the previous example, the name of the driver is circled in red. Use this name when you create the external data source.

> **Important**
> In order to improve query performance, enable connection pooling. This can be accomplished from the **ODBC Data Source Administrator**.

**Linux**

The following example demonstrates the SQL ODBC driver on Ubuntu.

> **Tip**
> If you haven't already, [install PolyBase on Linux](<../polybase_linux_setup/_index.md>).

1. Add the Microsoft repository:

   1. Import the Microsoft GPG key.

      ```bash
      curl https://packages.microsoft.com/keys/microsoft.asc | sudo gpg --dearmor -o /usr/share/keyrings/microsoft-prod.gpg
      ```

   1. Add the Microsoft repository to your system.

      ```bash
      curl https://packages.microsoft.com/config/ubuntu/$(lsb_release -rs)/prod.list | sudo tee /etc/apt/sources.list.d/mssql-release.list
      ```

1. Update the package list.

   ```bash
   sudo apt update
   ```

1. Install the ODBC driver.

   Install the latest version of the ODBC driver. The following example installs version 18.

   ```bash
   sudo ACCEPT_EULA=Y apt-get install -y msodbcsql18
   ```

Installation creates the following files:

| File | Description |
| --- | --- |
| `/etc/odbcinst.ini` | Driver name, description, and version information. |
| `/etc/odbc.ini` | DSN name, encryption, and other specifications. |

You need to create the `odbc.ini` file based on the driver's properties and specifications. Multiple drivers share the same `odbc.ini` and `odbcinst.ini` files, with multiple entries.

### Example files

#### Example odbc.ini

In this example, `driver_name` must match the name from `odbcinst.ini`.

```ini
[MyDSN]
Driver = driver_name
Server = your_server_name
Database = your_database_name
Trusted_Connection = yes
```

#### Sybase example odbcinst.ini

```ini
[ODBC Drivers]
Devart ODBC Driver for ASE=installed
[Devart ODBC Driver for ASE]
Driver=/usr/share/devart/odbcase/libdevartodbcase.3.5.0.so
```

#### Sybase example odbc.ini

```ini
[ODBC Data Sources]
DEVART_ASE=Devart ODBC Driver for ASE
[DEVART_ASE]
Driver=Devart ODBC Driver for ASE
Data Source=database_server_ip
Port=5000
Database=master
QuotedIdentifier=1
```

For the full list of supported parameters check the driver provider's documentation.

### Limitations

PolyBase for SQL Server on Linux uses an external service to safely isolate and load the drivers. This service is started by default when the PolyBase package (`mssql-server-polybase`) is installed.

The service uses the default port number `25100`. If this port is in use, it fails with the following message:

```output
Failed to bind port "127.0.0.1:25100"
```

You can find this message in PolyBase's log file, located at: `/var/opt/mssql-polybase-ees/log/`. In SQL Server 2025 (17.x) and later versions, the location has moved to `/var/opt/mssql/log/polybase-ees-log`.

To fix, customize the service to use an available port and restart.

1. Find and edit the `/var/opt/mssql/binn/PolyBase/DMs.exe.config` file. Locate the key entry `EESPort`, and assign the new port.

1. Find and edit the `/var/opt/mssql/binn/PolyBase/DWEngineService.exe.config` file. Locate the key entry `EESPort`, and assign the new port.

1. Run the following command to restart the service informing the new port:

   ```bash
   sudo /opt/mssql/lib/dotnet6/dotnet/opt/mssql/lib/ExternalExecutionService.dll -port <newportnumber>
   ```

   In SQL Server 2025 (17.x) and later versions, use the following command instead:

   ```bash
   sudo /opt/mssql/bin/mssql-conf set polybaseEES eesport <newportnumber>
   ```

1. You're prompted to restart the PolyBase service.

   ```bash
   systemctl restart mssql-ees.service
   ```

---
