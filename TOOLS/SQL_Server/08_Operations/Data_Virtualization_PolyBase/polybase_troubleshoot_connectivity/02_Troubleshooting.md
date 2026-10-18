---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_troubleshoot_connectivity/02_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshoot-connectivity"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot PolyBase Kerberos connectivity - Troubleshooting

[← Prerequisites + Introduction](<01_Prerequisites_Introduction.md>) · [Arguments →](<03_Arguments.md>) · section 2/8 of [Troubleshoot PolyBase Kerberos connectivity](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - To troubleshoot authentication problems for PolyBase with a Kerberos-secured Hadoop cluster, you can use interactive diagnostics built into PolyBase.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshoot-connectivity](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshoot-connectivity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

PolyBase uses the following configuration XML files to store properties of the Hadoop cluster:

- `core-site.xml`
- `hdfs-site.xml`
- `hive-site.xml`
- `jaas.conf`
- `mapred-site.xml`
- `yarn-site.xml`

You can find these files in the following path:

`[System Drive]:{install path}{MSSQL##.INSTANCENAME}\MSSQL\Binn\PolyBase\Hadoop\conf`

For example, the default path for SQL Server 2016 (13.x) is `C:\Program Files\Microsoft SQL Server\MSSQL13.MSSQLSERVER\MSSQL\Binn\PolyBase\Hadoop\conf`.

Edit `core-site.xml` and add these properties. Set the values according to your environment:

```xml
<property>
    <name>polybase.kerberos.realm</name>
    <value>CONTOSO.COM</value>
</property>
<property>
    <name>polybase.kerberos.kdchost</name>
    <value>kerberos.contoso.com</value>
</property>
<property>
    <name>hadoop.security.authentication</name>
    <value>KERBEROS</value>
</property>
```

> **Note**
> The value for `polybase.kerberos.realm` property needs to be all uppercase.

You need to update the other XML files if you want to enable pushdown operations. You can access the HDFS file system with just this file configured.

The tool runs independently of SQL Server, so it doesn't need to be running. You don't need to restart it if you update the configuration XML files. To run the tool, execute the following commands on the host with SQL Server installed:

```console
cd C:\Program Files\Microsoft SQL Server\MSSQL13.MSSQLSERVER\MSSQL\Binn\PolyBase
java -classpath ".\Hadoop\conf;.\Hadoop\*;.\Hadoop\HDP2_2\*" com.microsoft.polybase.client.HdfsBridge {Name Node Address} {Name Node Port} {Service Principal} {Filepath containing Service Principal's Password} {Remote HDFS file path (optional)}
```

In SQL Server 2019 (15.x) and later versions, when you install the PolyBase feature, you can either reference an existing Java Runtime Environment or install AZUL-OpenJDK-JRE. If you select AZUL-OpenJDK-JRE, `java.exe` isn't part of the `$PATH` environment variable and you might encounter the error

```output
'java' isn't recognized as an internal or external command, operable program or batch file.
```

If this error occurs, add the path to `java.exe` to the session `$PATH` environment variable. The default installation path of the Java executable is `C:\Program Files\Microsoft SQL Server\MSSQL15.<instance name>\AZUL-OpenJDK-JRE\bin`. If that is the path, then you need to execute the following command before executing the `java` command to run the Kerberos Connectivity Troubleshooting tool.

```console
set PATH=%PATH%;C:\Program Files\Microsoft SQL Server\MSSQL15.{instance name}\AZUL-OpenJDK-JRE\bin
```
