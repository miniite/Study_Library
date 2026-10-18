---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sql_execution_tutorial/06_Security_best_practices"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sql-execution-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Statement Execution API: Run SQL on warehouses - Security best practices

[← Step 4: Cancel a SQL statement's execution](<05_Step_4_Cancel_a_SQL_statement_s_ex.md>) · [overview ↑](<_index.md>) · section 6/6 of [Statement Execution API: Run SQL on warehouses](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to use the SQL Statement Execution API in Databricks SQL with this hands-on tutorial.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sql-execution-tutorial](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sql-execution-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Databricks SQL Statement Execution API increases the security of data transfers by using end-to-end transport layer security (TLS) encryption and short-lived credentials such as SAS tokens.

There are several layers in this security model. At the transport layer, it is only possible to call the Databricks SQL Statement Execution API by using TLS 1.2 or above. Also, callers of the Databricks SQL Statement Execution API must be authenticated with a valid Azure Databricks [personal access token](<../pat/_index.md>), [OAuth access token](<../oauth_u2m/_index.md>), or [Microsoft Entra ID (formerly Azure Active Directory) token](<../auth.md>) that maps to a user who has the entitlement to use Databricks SQL. This user must have [CAN USE](<../../26_Security_compliance/access_control/_index.md>) access for the specific SQL warehouse that is being used, and access can be restricted with [IP access lists](<../../26_Security_compliance/ip_access_list_workspace.md>). This applies to all requests to the Databricks SQL Statement Execution API. Furthermore, for executing statements, the authenticated user must have permission to the data objects (such as tables, views, and functions) that are used in each statement. This is enforced by existing access control mechanisms in Unity Catalog or by using table ACLs. (See [Data governance with Unity Catalog](<../../27_Unity_Catalog/data_governance.md>) for more details.) This also means that only the user who executes a statement can make fetch requests for the statement's results.

Databricks recommends the following security best practices whenever you use the Databricks SQL Statement Execution API along with the `EXTERNAL_LINKS` disposition to retrieve large data sets:

- Remove the Databricks authorization header for Azure storage requests
- Protect SAS URLs and SAS tokens
- Configure network restrictions on storage accounts

The `EXTERNAL_LINKS` disposition can be disabled upon request by creating a support case. To make this request, contact your Databricks account team.

### Remove the Databricks authorization header for Azure storage requests

All calls to the Databricks SQL Statement Execution API that use `curl` must include an `Authorization` header that contains Azure Databricks access credentials. Do not include this `Authorization` header whenever you download data from Azure storage. This header is not required and might unintentionally expose your Azure Databricks access credentials.

### Protect SAS URLs and SAS tokens

Whenever you use the `EXTERNAL_LINKS` disposition, a short-lived SAS URL is generated, which the caller can use to download the results directly from Azure storage by using TLS. As a short-lived SAS token is embedded within this SAS URL, you should protect both the SAS URL and SAS token.

### Configure network restrictions on storage accounts

Whenever you use the `EXTERNAL_LINKS` disposition, the client obtains SAS URLs to download query results directly from Azure storage.

Databricks recommends that you enable [storage firewall support](<../../26_Security_compliance/firewall_support/_index.md>) on your workspace storage account to block public network access and restrict all access to authorized networks, including the SAS URLs used to download query results. Enabling firewall support has prerequisites and changes how clients connect, so review the linked page before you enable it.
