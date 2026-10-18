---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_troubleshoot_connectivity/05_Checkpoint_3"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshoot-connectivity"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot PolyBase Kerberos connectivity - Checkpoint 3

[← Checkpoint 1](<04_Checkpoint_1.md>) · [Checkpoint 4 →](<06_Checkpoint_4.md>) · section 5/8 of [Troubleshoot PolyBase Kerberos connectivity](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - To troubleshoot authentication problems for PolyBase with a Kerberos-secured Hadoop cluster, you can use interactive diagnostics built into PolyBase.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshoot-connectivity](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshoot-connectivity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A second hex dump shows that SQL Server successfully uses the TGT and gets the right Service Ticket for the name node's SPN from the KDC.

```output
>>> KrbKdcReq send: kdc=kerberos.contoso.com UDP:88, timeout=30000, number of retries =3, #bytes=664
>>> KDCCommunication: kdc=kerberos.contoso.com UDP:88, timeout=30000,Attempt =1, #bytes=664
>>> KrbKdcReq send: #bytes read=669
>>> KdcAccessibility: remove kerberos.contoso.com
>>> EType: sun.security.krb5.internal.crypto.Des3CbcHmacSha1KdEType
>>> KrbApReq: APOptions are 00100000 00000000 00000000 00000000
>>> EType: sun.security.krb5.internal.crypto.Des3CbcHmacSha1KdEType
Krb5Context setting mySeqNumber to: 1033039363
Created InitSecContextToken:
0000: 01 00 6E 82 02 4B 30 82 02 47 A0 03 02 01 05 A1 ..n..K0..G......
0010: 03 02 01 0E A2 07 03 05 00 20 00 00 00 A3 82 01 ......... ......
0020: 63 61 82 01 5F 30 82 01 5B A0 03 02 01 05 A1 0E ca.._0..[.......
0030: 1B 0C 41 50 53 48 44 50 4D 53 2E 43 4F 4D A2 26 ..CONTOSO.COM.&
0040: 30 24 A0 03 02 01 00 A1 1D 30 1B 1B 02 6E 6E 1B 0$.......0...nn.
0050: 15 73 68 61 73 74 61 2D 68 64 70 32 35 2D 30 30 .hadoop-hdp25-00
0060: 2E 6C 6F 63 61 6C A3 82 01 1A 30 82 01 16 A0 03 .local....0.....
0070: 02 01 10 A1 03 02 01 01 A2 82 01 08 04 82 01 04 ................
*[...Condensed...]*
0240: 03 E3 68 72 C4 D2 8D C2 8A 63 52 1F AE 26 B6 88 ..hr.....cR..&..
0250: C4 .
```
