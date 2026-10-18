---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_troubleshoot_connectivity/06_Checkpoint_4"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshoot-connectivity"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot PolyBase Kerberos connectivity - Checkpoint 4

[← Checkpoint 3](<05_Checkpoint_3.md>) · [Common errors →](<07_Common_errors.md>) · section 6/8 of [Troubleshoot PolyBase Kerberos connectivity](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - To troubleshoot authentication problems for PolyBase with a Kerberos-secured Hadoop cluster, you can use interactive diagnostics built into PolyBase.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshoot-connectivity](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshoot-connectivity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Finally, the file properties of the target path print along with a confirmation message. The file properties confirm that SQL Server authenticates by Hadoop using the ST and grants a session to access the secured resource.

Reaching this point confirms that: (i) the three actors communicate correctly, (ii) the `core-site.xml` and `jaas.conf` are correct, and (iii) your KDC recognizes your credentials.

```output
[2017-04-25 21:34:35,096] INFO 2235[main] - com.microsoft.polybase.client.HdfsBridge.main(HdfsBridge.java:1586) - File properties for "/": FileStatus{path=hdfs://10.193.27.232:8020/; isDirectory=true; modification_time=1492028259862; access_time=0; owner=hdfs; group=hdfs; permission=rwxr-xr-x; isSymlink=false}
[2017-04-25 21:34:35,098] INFO 2237[main] - com.microsoft.polybase.client.HdfsBridge.main(HdfsBridge.java:1587) - Successfully accessed the external file system.
```
