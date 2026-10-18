---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/configure_a_firewall_for_filestream_access"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/configure-a-firewall-for-filestream-access"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a Firewall for FILESTREAM Access

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/blob/configure-a-firewall-for-filestream-access)

<!-- explainer:start -->
> **From Microsoft Learn** - Use FILESTREAM in a firewall-protected environment by opening the Windows file-sharing ports 139 and 445 to configure the firewall for FILESTREAM access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/configure-a-firewall-for-filestream-access](https://learn.microsoft.com/en-us/sql/relational-databases/blob/configure-a-firewall-for-filestream-access); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)
  To use FILESTREAM in a firewall-protected environment, both the client and server must be able to resolve DNS names to the server that contains the FILESTREAM files. FILESTREAM requires the Windows file-sharing ports 139 and 445 to be open.  
  
### To open the Windows file-sharing ports on a computer that is running Windows 7  
  
1.  In Control Panel, open **Windows Firewall**.  
  
2.  In the left pane, click **Advanced settings**. If you're prompted for an administrator password or confirmation, type the password or provide confirmation.  
  
3.  In the **Windows Firewall with Advanced Security** dialog box, in the left pane, click **Inbound Rules**, and then, in the right pane, click **New Rule**.  
  
4.  Follow the instructions in the New Inbound Rule wizard to add TCP port 139.  
  
5.  Repeat the previous step to add TCP port 445.  
  
6.  Close the **Windows Firewall with Advanced Security** dialog box.
