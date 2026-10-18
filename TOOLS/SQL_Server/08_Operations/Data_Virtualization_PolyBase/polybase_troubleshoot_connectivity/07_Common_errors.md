---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_troubleshoot_connectivity/07_Common_errors"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshoot-connectivity"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot PolyBase Kerberos connectivity - Common errors

[← Checkpoint 4](<06_Checkpoint_4.md>) · [Debugging tips →](<08_Debugging_tips.md>) · section 7/8 of [Troubleshoot PolyBase Kerberos connectivity](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - To troubleshoot authentication problems for PolyBase with a Kerberos-secured Hadoop cluster, you can use interactive diagnostics built into PolyBase.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshoot-connectivity](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshoot-connectivity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you run the tool and the file properties of the target path *don't* print (Checkpoint 4), an exception throws midway. Review the exception and consider the context of where in the four-step flow it occurred. Consider the following common issues that can occur, in order:

| Exception and messages | Cause |
| --- | --- |
| `org.apache.hadoop.security.AccessControlException`<br />`SIMPLE authentication is not enabled. Available:[TOKEN, KERBEROS]` | The `core-site.xml` file doesn't set the `hadoop.security.authentication` property to `KERBEROS`. |
| `javax.security.auth.login.LoginException`<br />`Client not found in Kerberos database (6) - CLIENT_NOT_FOUND` | The admin Service Principal doesn't exist in the realm specified in `core-site.xml`. |
| `javax.security.auth.login.LoginException`<br />`Checksum failed` | Admin Service Principal exists, but bad password. |
| `Native config name: C:\Windows\krb5.ini`<br />`Loaded from native config` | This message indicates that Java's krb5LoginModule detected custom client configurations on your machine. Check your custom client settings as they might be causing the issue. |
| `javax.security.auth.login.LoginException`<br />`java.lang.IllegalArgumentException`<br />`Illegal principal name <admin_user@CONTOSO.COM>: org.apache.hadoop.security.authentication.util.KerberosName$NoMatchingRule: No rules applied to <admin_user@CONTOSO.COM>` | Add the `hadoop.security.auth_to_local` property to `core-site.xml` with the appropriate rules per the Hadoop cluster. |
| `java.net.ConnectException`<br />`Attempting to access external filesystem at URI: hdfs://10.193.27.230:8020`<br />`Call From IAAS16981207/10.107.0.245 to 10.193.27.230:8020 failed on connection exception` | Authentication against the KDC succeeds, but it fails to access the Hadoop name node. Check the name node IP and port. Verify the firewall is disabled on Hadoop. |
| `java.io.FileNotFoundException`<br />`File does not exist: /test/data.csv` | Authentication succeeds, but the location specified doesn't exist. Check the path or test with root `/` first. |
