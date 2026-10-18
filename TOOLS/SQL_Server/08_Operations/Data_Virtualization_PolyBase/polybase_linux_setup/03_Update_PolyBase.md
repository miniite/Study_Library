---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_linux_setup/03_Update_PolyBase"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-linux-setup"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Install PolyBase on Linux - Update PolyBase

[← Install PolyBase](<02_Install_PolyBase.md>) · [PolyBase offline installation →](<04_PolyBase_offline_installation.md>) · section 3/4 of [Install PolyBase on Linux](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to install SQL Server PolyBase on Linux. PolyBase enables you to run external queries against remote data sources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-linux-setup](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-linux-setup); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you already have `mssql-server-polybase` installed, you can update to the latest version with the following commands:

**Red Hat Enterprise Linux (RHEL)**

### RHEL with Hadoop

**Applies to**: SQL Server 2019 (15.x) only.

```console
sudo yum remove -y mssql-server-polybase-hadoop
sudo yum remove -y mssql-server-polybase
sudo yum check-update
sudo yum install -y mssql-server-polybase
sudo yum install -y mssql-server-polybase-hadoop
```

### RHEL without Hadoop

```console
sudo yum remove -y mssql-server-polybase
sudo yum check-update
sudo yum install -y mssql-server-polybase
```

Restart the SQL Server instance when prompted:

```console
sudo systemctl restart mssql-server
```

**Ubuntu**

### Ubuntu with Hadoop

**Applies to**: SQL Server 2019 (15.x) only.

```console
sudo apt-get remove mssql-server-polybase-hadoop
sudo apt-get remove mssql-server-polybase
sudo apt-get update
sudo apt-get install mssql-server-polybase
sudo apt-get install mssql-server-polybase-hadoop
```

### Ubuntu without Hadoop

```console
sudo apt-get remove mssql-server-polybase
sudo apt-get update
sudo apt-get install mssql-server-polybase
```

Restart the SQL Server instance when prompted:

```console
sudo systemctl restart mssql-server
```

**SUSE Linux Enterprise Server (SLES)**

### SLES

```console
sudo zypper remove mssql-server-polybase
sudo zypper refresh
sudo zypper install mssql-server-polybase
```

Restart the SQL Server instance when prompted:

```console
sudo systemctl restart mssql-server
```

---

> **Note**
> After installation, [enable the PolyBase feature](#enable).
