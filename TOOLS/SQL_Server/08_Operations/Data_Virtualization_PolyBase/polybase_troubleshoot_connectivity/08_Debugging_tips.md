---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_troubleshoot_connectivity/08_Debugging_tips"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshoot-connectivity"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot PolyBase Kerberos connectivity - Debugging tips

[← Common errors](<07_Common_errors.md>) · [overview ↑](<_index.md>) · section 8/8 of [Troubleshoot PolyBase Kerberos connectivity](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - To troubleshoot authentication problems for PolyBase with a Kerberos-secured Hadoop cluster, you can use interactive diagnostics built into PolyBase.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshoot-connectivity](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshoot-connectivity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### MIT KDC

You can view all the SPNs registered with the KDC, including the admins, by running **kadmin.local** > (admin account) > **listprincs** on the KDC host or any configured KDC client. If you properly configure Kerberos on the Hadoop cluster, there's one SPN for each service available in the cluster (for example: `nn`, `dn`, `rm`, `yarn`, `spnego`, and so on). You can see their corresponding keytab files (password substitutes) under `/etc/security/keytabs`, by default. The KDC private key encrypts these files.

To verify the admin credentials on the KDC locally, use [`kinit`](https://web.mit.edu/kerberos/krb5-1.12/doc/user/user_commands/kinit.html). For example, you can run `kinit identity@MYREALM.COM`. If the identity exists, you're prompted for a password.

The KDC logs are available in `/var/log/krb5kdc.log`, by default. The logs include all of the requests for tickets, including the client IP that made the request. There are two requests from the SQL Server machine's IP where you ran the tool: first for the TGT from the Authenticating Server as an `AS_REQ`, followed by a `TGS_REQ` for the ST from the Ticket Granting Server.

```output
[root@MY-KDC log]# tail -2 /var/log/krb5kdc.log
May 09 09:48:26 MY-KDC.local krb5kdc[2547](info): **AS_REQ** (3 etypes {17 16 23}) 10.107.0.245: ISSUE: authtime 1494348506, etypes {rep=16 tkt=16 ses=16}, admin_user@CONTOSO.COM for **krbtgt/CONTOSO.COM@CONTOSO.COM**
May 09 09:48:29 MY-KDC.local krb5kdc[2547](info): **TGS_REQ** (3 etypes {17 16 23}) 10.107.0.245: ISSUE: authtime 1494348506, etypes {rep=16 tkt=16 ses=16}, admin_user@CONTOSO.COM for **nn/hadoop-hdp25-00.local@CONTOSO.COM**
```

### Active Directory

In Active Directory, you can view the SPNs by navigating to **Control Panel** > **Active Directory Users and Computers**, then going to `<MyRealm>` and selecting `<MyOrganizationalUnit>`. If you properly configure Kerberos on the Hadoop cluster, there's one SPN for each service available in the cluster (for example: `nn`, `dn`, `rm`, `yarn`, `spnego`, and so on).

### General debugging tips

It's helpful to have some Java experience to look into the logs and debug the Kerberos issues, which are independent of SQL Server PolyBase feature.

If you're still having issues accessing Kerberos, follow these steps to debug:

1. Make sure you can access the Kerberos HDFS data from outside SQL Server. You can either:

   - Write your own Java program, or use the `HdfsBridge` class from PolyBase installation folder. For example:

     ```console
     -classpath ".\Hadoop\conf;.\Hadoop\*;.\Hadoop\HDP2_2\*" com.microsoft.polybase.client.HdfsBridge 10.193.27.232 8020 admin_user C:\temp\kerberos_pass.txt
     ```

   In the preceding example, `admin_user` includes only the user name - not any domain part.

1. If you can't access Kerberos HDFS data from outside PolyBase:

   - There are two types of Kerberos authentication: Active directory Kerberos authentication, and MIT Kerberos authentication.

   - Make sure the user exists in domain account and use the same user account while trying to access HDFS.

1. For active directory Kerberos, make sure you can see cached ticket using `klist` command on Windows.

   Connect to the PolyBase machine and run `klist` and `klist tgt` in command prompt to see if the KDC, username, and encryption types are correct.

1. If KDC can only support AES-256, make sure [JCE policy files](https://www.oracle.com/java/technologies/downloads) are installed.

## Related content

- [Integrating PolyBase with Cloudera using Active Directory Authentication](https://learn.microsoft.com/en-us/archive/blogs/microsoftrservertigerteam/integrating-polybase-with-cloudera-using-active-directory-authentication)
- [Cloudera's Guide to setting up Kerberos for CDH](https://docs-archive.cloudera.com/documentation/enterprise/5-6-x/topics/cm_sg_principal_keytab.html)
- [Hortonworks' Guide to Setting up Kerberos for HDP](https://docs-archive.cloudera.com/HDPDocuments/Ambari-2.2.0.0/bk_Ambari_Security_Guide/content/ch_configuring_amb_hdp_for_kerberos.html)
- [Monitor and troubleshoot PolyBase](<../polybase_troubleshooting/_index.md>)
- [PolyBase errors and possible solutions](<../polybase_errors_and_possible_solutions.md>)
