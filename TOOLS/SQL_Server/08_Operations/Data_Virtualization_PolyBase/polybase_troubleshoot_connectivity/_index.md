---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_troubleshoot_connectivity"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshoot-connectivity"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot PolyBase Kerberos connectivity

**Learn page, split into 8 sections** · `troubleshooting` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshoot-connectivity)

<!-- explainer:start -->
> **From Microsoft Learn** - To troubleshoot authentication problems for PolyBase with a Kerberos-secured Hadoop cluster, you can use interactive diagnostics built into PolyBase.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshoot-connectivity](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshoot-connectivity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2016 (13.x) and later versions on Windows

To troubleshoot authentication problems when using PolyBase with a Kerberos-secured Hadoop cluster, use the interactive diagnostics built into PolyBase.

This article serves as a guide to walk through the debugging process of such issues by using these built-in diagnostics.

> **Tip**
> If you experience HDFS Kerberos failure while creating an external table in a Kerberos secured HDFS cluster, you can run the [HDFS Kerberos Tester](https://github.com/microsoft/sql-server-samples/tree/master/samples/manage/hdfs-kerberos-tester) to troubleshoot HDFS Kerberos connections for PolyBase.
>
> This tool helps you rule out non-SQL Server issues, so you can concentrate on resolving HDFS Kerberos setup issues. It helps you identify problems with username and password misconfigurations, and cluster Kerberos setup misconfigurations.
>
> This tool is independent from SQL Server. It's available as a Jupyter Notebook.

## Sections (read in order)

1. [Prerequisites + Introduction](<01_Prerequisites_Introduction.md>)
2. [Troubleshooting](<02_Troubleshooting.md>)
3. [Arguments](<03_Arguments.md>)
4. [Checkpoint 1](<04_Checkpoint_1.md>)
5. [Checkpoint 3](<05_Checkpoint_3.md>)
6. [Checkpoint 4](<06_Checkpoint_4.md>)
7. [Common errors](<07_Common_errors.md>)
8. [Debugging tips](<08_Debugging_tips.md>)
