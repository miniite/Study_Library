---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_linux_setup/02_Install_PolyBase"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-linux-setup"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Install PolyBase on Linux - Install PolyBase

[← Prerequisites](<01_Prerequisites.md>) · [Update PolyBase →](<03_Update_PolyBase.md>) · section 2/4 of [Install PolyBase on Linux](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to install SQL Server PolyBase on Linux. PolyBase enables you to run external queries against remote data sources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-linux-setup](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-linux-setup); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Install PolyBase for your operating system:

- Red Hat Enterprise Linux (RHEL)
- Ubuntu
- SUSE Linux Enterprise Server (SLES)

**Red Hat Enterprise Linux (RHEL)**

### Install on RHEL

**Applies to**: SQL Server 2019 (15.x) and later versions.

1. Download the Microsoft Red Hat repository configuration file.

   For RHEL 10:

   ```console
   sudo curl -o /etc/yum.repos.d/msprod.repo https://packages.microsoft.com/config/rhel/10/prod.repo
   ```

   For RHEL 9:

   ```console
   sudo curl -o /etc/yum.repos.d/msprod.repo https://packages.microsoft.com/config/rhel/9/prod.repo
   ```

   For RHEL 8:

   ```console
   sudo curl -o /etc/yum.repos.d/msprod.repo https://packages.microsoft.com/config/rhel/8/prod.repo
   ```

   For RHEL 7:

   ```console
   sudo curl -o /etc/yum.repos.d/msprod.repo https://packages.microsoft.com/config/rhel/7/prod.repo
   ```

1. Use the following command to install the `mssql-server-polybase` on Red Hat Enterprise Linux:

   ```console
   sudo yum install -y mssql-server-polybase
   ```

1. Restart the SQL Server instance when prompted:

   ```console
   sudo systemctl restart mssql-server
   ```

> **Note**
> After installation, [enable the PolyBase feature](#enable).

### Install Hadoop on RHEL

**Applies to**: SQL Server 2019 (15.x) only.

1. Use the following command to install the `mssql-server-polybase-hadoop` package:

   ```console
   sudo yum install -y mssql-server-polybase-hadoop
   ```

   The PolyBase Hadoop package depends on the following packages:

   - `mssql-server`
   - `mssql-server-polybase`
   - `mssql-server-extensibility`
   - `mssql-zulu-jre-11`

1. Restart `launchpadd` when prompted:

   ```console
   sudo systemctl restart mssql-launchpadd
   ```

> **Note**
> After installation, you must [set the Hadoop connectivity level](<../polybase_connectivity_configuration_transact.md#c-set-hadoop-connectivity>).

If you need an offline installation, find the PolyBase package download in the [Latest updates and version history for SQL Server on Linux](https://support.microsoft.com/help/5122767). Then use the same offline installation steps described in the article [Install SQL Server](https://learn.microsoft.com/en-us/sql/linux/sql-server-linux-setup#offline).

**Ubuntu**

### Install on Ubuntu

**Applies to**: SQL Server 2019 (15.x) and later versions.

1. Register the Microsoft Ubuntu repository.

   For Ubuntu 16.04:

   ```console
   curl https://packages.microsoft.com/config/ubuntu/16.04/prod.list | sudo tee /etc/apt/sources.list.d/msprod.list
   ```

   For Ubuntu 18.04:

   ```console
   curl https://packages.microsoft.com/config/ubuntu/18.04/prod.list | sudo tee /etc/apt/sources.list.d/msprod.list
   ```

   For Ubuntu 20.04:

   ```console
   curl https://packages.microsoft.com/config/ubuntu/20.04/prod.list | sudo tee /etc/apt/sources.list.d/msprod.list
   ```

   For Ubuntu 22.04:

   ```console
   curl https://packages.microsoft.com/config/ubuntu/22.04/prod.list | sudo tee /etc/apt/sources.list.d/msprod.list
   ```

   For Ubuntu 24.04:

   ```console
   curl https://packages.microsoft.com/config/ubuntu/24.04/prod.list | sudo tee /etc/apt/sources.list.d/msprod.list
   ```

1. Use the following command to install the `mssql-server-polybase` on Ubuntu:

   ```console
   sudo apt-get install mssql-server-polybase
   ```

1. Restart the SQL Server instance when prompted:

   ```console
   sudo systemctl restart mssql-server
   ```

> **Note**
> After installation, [enable the PolyBase feature](#enable).

If you need an offline installation, find the PolyBase package download in the [Latest updates and version history for SQL Server on Linux](https://support.microsoft.com/help/5122767). Then use the same offline installation steps described in the article [Install SQL Server](https://learn.microsoft.com/en-us/sql/linux/sql-server-linux-setup#offline).

### Install Hadoop on Ubuntu

**Applies to**: SQL Server 2019 (15.x) only.

1. Use the following command to install the `mssql-server-polybase-hadoop` package:

   ```console
   sudo apt-get install mssql-server-polybase-hadoop
   ```

   The PolyBase Hadoop package depends on the following packages:

   - `mssql-server`
   - `mssql-server-polybase`
   - `mssql-server-extensibility`
   - `mssql-zulu-jre-11`

1. Restart `launchpadd` when prompted:

   ```console
   sudo systemctl restart mssql-launchpadd
   ```

> **Note**
> After installation, you must [set the Hadoop connectivity level](<../polybase_configure_hadoop/01_Prerequisites.md#configure-hadoop-connectivity>). This step only applies to SQL Server 2019 (15.x).

**SUSE Linux Enterprise Server (SLES)**

### Install on SLES

**Applies to**: SQL Server 2019 (15.x) and later versions.

1. Add the Microsoft SQL Server repository to Zypper.

   For SLES 12:

   ```console
   sudo zypper addrepo -fc https://packages.microsoft.com/config/sles/12/prod.repo
   sudo zypper --gpg-auto-import-keys refresh
   ```

   For SLES 15:

   ```console
   sudo zypper addrepo -fc https://packages.microsoft.com/config/sles/15/prod.repo
   sudo zypper --gpg-auto-import-keys refresh
   ```

1. Use the following commands to install the `mssql-server-polybase` package on SUSE Linux Enterprise Server:

   ```console
   sudo zypper install mssql-server-polybase
   ```

1. Restart the SQL Server instance when prompted:

   ```console
   sudo systemctl restart mssql-server
   ```

> **Note**
> After installation, [enable the PolyBase feature](#enable).

If you need an offline installation, find the PolyBase package download in the [Latest updates and version history for SQL Server on Linux](https://support.microsoft.com/help/5122767). Then use the same offline installation steps described in the article [Install SQL Server](https://learn.microsoft.com/en-us/sql/linux/sql-server-linux-setup#offline).

---

<a id="enable"></a>

## Enable PolyBase

After installation, enable PolyBase to access its features. Connect to the installed SQL Server instance and run the following Transact-SQL command:

```sql
EXECUTE sp_configure
    @configname = 'polybase enabled',
    @configvalue = 1;

RECONFIGURE WITH OVERRIDE;
```

### Trace flag

**Applies to**: SQL Server 2022 (16.x)

To use PolyBase capabilities on Linux, you must enable [trace flag 13702](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-traceon-trace-flags-transact-sql#tf13702) during SQL Server start up. For more information, see [Configure SQL Server on Linux with the mssql-conf tool](https://learn.microsoft.com/en-us/sql/linux/sql-server-linux-configure-mssql-conf).
