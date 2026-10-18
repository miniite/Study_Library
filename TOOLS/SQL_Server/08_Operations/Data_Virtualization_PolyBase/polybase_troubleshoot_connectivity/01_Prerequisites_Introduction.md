---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_troubleshoot_connectivity/01_Prerequisites_Introduction"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshoot-connectivity"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot PolyBase Kerberos connectivity - Prerequisites + Introduction

[← overview](<_index.md>) · [Troubleshooting →](<02_Troubleshooting.md>) · section 1/8 of [Troubleshoot PolyBase Kerberos connectivity](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - To troubleshoot authentication problems for PolyBase with a Kerberos-secured Hadoop cluster, you can use interactive diagnostics built into PolyBase.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshoot-connectivity](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshoot-connectivity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

1. SQL Server 2016 (13.x) RTM CU6, SQL Server 2016 (13.x) SP1 CU3, or SQL Server 2017 (14.x) and later versions with PolyBase installed

1. A Hadoop cluster (Cloudera or Hortonworks) secured with Kerberos (Active Directory or MIT)

It helps to first understand the Kerberos protocol at a high level. Three actors are involved:

1. Kerberos client (SQL Server)
1. Secured resource (HDFS, MR2, YARN, Job History, and others)
1. Key distribution center (referred to as a domain controller in Active Directory)

When you configure Kerberos on the Hadoop cluster, you register each Hadoop secured resource in the Key Distribution Center (KDC) with a unique Service Principal Name (SPN). The client needs to get a temporary user ticket, called a Ticket Granting Ticket (TGT), so it can request another temporary ticket, called a Service Ticket (ST), from the KDC for the specific SPN it wants to access.

In PolyBase, when you request authentication against any Kerberos-secured resource, the following four-round-trip handshake takes place:

1. SQL Server connects to the KDC and gets a TGT for the user. The KDC private key encrypts the TGT.

1. SQL Server calls the Hadoop secured resource, HDFS, and determines which SPN it needs an ST for.

1. SQL Server goes back to the KDC, passes the TGT back, and requests an ST to access that particular secured resource. The secured service's private key encrypts the ST.

1. SQL Server forwards the ST to Hadoop and gets authenticated to have a session created against that service.

![Diagram of PolyBase in SQL Server.](<../../../_media/polybase_sqlserver_6762c7.png>)

Issues with authentication fall into one or more of the previous steps. To help with faster debugging, PolyBase provides an integrated diagnostics tool to help identify the point of failure.
