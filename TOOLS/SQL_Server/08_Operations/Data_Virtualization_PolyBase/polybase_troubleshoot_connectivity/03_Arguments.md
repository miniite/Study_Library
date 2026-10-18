---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_troubleshoot_connectivity/03_Arguments"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshoot-connectivity"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot PolyBase Kerberos connectivity - Arguments

[← Troubleshooting](<02_Troubleshooting.md>) · [Checkpoint 1 →](<04_Checkpoint_1.md>) · section 3/8 of [Troubleshoot PolyBase Kerberos connectivity](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - To troubleshoot authentication problems for PolyBase with a Kerberos-secured Hadoop cluster, you can use interactive diagnostics built into PolyBase.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshoot-connectivity](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshoot-connectivity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Argument | Description |
| --- | --- |
| *Name Node Address* | The IP or FQDN of the name node. Refers to the `LOCATION` argument in your `CREATE EXTERNAL DATA SOURCE` Transact-SQL. **Note**: the SQL Server 2019 version of the tool requires `hdfs://` to precede the IP or FQDN. |
| *Name Node Port* | The port of the name node. Refers to the `LOCATION` argument in your `CREATE EXTERNAL DATA SOURCE` T-SQL. For example, 8020. |
| *Service Principal* | The admin service principal to your KDC. Matches the `IDENTITY` argument in your `CREATE DATABASE SCOPED CREDENTIAL` T-SQL. |
| *Service Password* | Instead of typing your password at the console, store it in a file and pass the file path here. The contents of the file should match what you use as your `SECRET` argument in your `CREATE DATABASE SCOPED CREDENTIAL` T-SQL. |
| *Remote HDFS file path (optional)* | The path of an existing file to access. If not specified, the root folder (`/`) is used. |

## Examples

```console
java -classpath ".\Hadoop\conf;.\Hadoop\*;.\Hadoop\HDP2_2\*" com.microsoft.polybase.client.HdfsBridge 10.193.27.232 8020 admin_user C:\temp\kerberos_pass.txt
```

The output is verbose for enhanced debugging, but there are only four main checkpoints to look for regardless of whether you're using MIT or AD. They correspond to the four steps outlined earlier.

The following excerpts are from an MIT KDC. Refer to complete sample outputs from both MIT and AD at the end of this article in the [Related content](#related-content).
