---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sp_invoke_external_rest_endpoint_transact_sql/01_Ways_to_mitigate_risk_of_unauthori"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sys.sp_invoke_external_rest_endpoint (Transact-SQL) - Ways to mitigate risk of unauthorized access or transfer of data

[← overview](<_index.md>) · [Arguments →](<02_Arguments.md>) · section 1/11 of [sys.sp_invoke_external_rest_endpoint (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/11)** - The sp_invoke_external_rest_endpoint stored procedure invokes an HTTPS REST endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Caution**
> Using the `sp_invoke_external_rest_endpoint` stored procedure allows for the transfer of data to an external entity.

To mitigate the risk of unauthorized access or transfer of data, consider the following security best practices:

- **Implement strong access controls**: Ensure that only authorized users have access to sensitive data and REST API endpoints. Use the [principle of least privilege](https://learn.microsoft.com/en-us/entra/identity-platform/secure-least-privileged-access), as well as database roles and privileges.
- **Proper authentication and authorization**: Ensure that all REST calls are authenticated and authorized to prevent unauthorized access.
- **Monitor and audit access**: Regularly monitor and audit access to the database and REST API calls to detect any suspicious activities.
- **Regular Security Assessments**: Conduct regular security assessments and vulnerability scans to identify and mitigate potential risks.
- **Employee training**: Educate employees about the risks of data exfiltration and the importance of following security protocols.

## Syntax

![](<../../../_media/topic_link_icon_370444.svg>) [Transact-SQL syntax conventions](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transact-sql-syntax-conventions-transact-sql)

```syntaxsql
sys.sp_invoke_external_rest_endpoint
    [ @url = ] N'url'
    [ , [ @payload = ] N'payload' ]
    [ , [ @headers = ] N'headers' ]
    [ , [ @method = ] { 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE' | 'HEAD' } ]
    [ , [ @timeout = ] timeout ]
    [ , [ @credential = ] N'credential' ]
    [ , [ @response = ] N'response' OUTPUT ]
    [ , [ @retry_count = ] retry_count ]
[ ; ]
```
