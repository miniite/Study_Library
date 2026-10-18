---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/quick_start_extended_events_in_sql_server/08_Appendix_Queries_to_find_Extended"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/quick-start-extended-events-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Extended Events - Appendix: Queries to find Extended Event permission holders

[← Extended Event scenarios and usage details](<07_Extended_Event_scenarios_and_usage.md>) · [overview ↑](<_index.md>) · section 8/8 of [Quickstart: Extended Events](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - This quickstart helps you use Extended Events, a lightweight performance monitoring system, to collect data to monitor and troubleshoot problems.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/quick-start-extended-events-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/quick-start-extended-events-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The permissions mentioned in this article are:

- `ALTER ANY EVENT SESSION`
- `VIEW SERVER STATE`
- `CONTROL SERVER`

The following `SELECT...UNION ALL` statement returns rows that show who has the necessary permissions for creating event sessions and querying the system catalog views for Extended Events.

```sql
-- Ascertain who has the permissions listed in the ON clause.
-- 'CONTROL SERVER' permission includes all lower permissions like
-- 'ALTER ANY EVENT SESSION' and 'VIEW SERVER STATE'.
SELECT 'Owner-is-Principal' AS [Type-That-Owns-Permission],
    NULL AS [Role-Name],
    prin.name AS [Owner-Name],
    PERM.permission_name COLLATE Latin1_General_CI_AS_KS_WS AS [Permission-Name]
FROM sys.server_permissions AS PERM
INNER JOIN sys.server_principals AS prin
    ON prin.principal_id = PERM.grantee_principal_id
WHERE PERM.permission_name IN (
    'CREATE ANY EVENT SESSION',
    'ALTER ANY EVENT SESSION',
    'VIEW SERVER PERFORMANCE STATE',
    'VIEW SERVER STATE',
    'CONTROL SERVER'
)
UNION ALL
-- Plus check for members of the 'sysadmin' fixed server role,
-- because 'sysadmin' includes the 'CONTROL SERVER' permission.
SELECT 'Owner-is-Role',
    prin.name, -- [Role-Name]
    CAST((IsNull(pri2.name, N'No members')) AS NVARCHAR(128)),
    NULL
FROM sys.server_role_members AS rolm
RIGHT JOIN sys.server_principals AS prin
    ON prin.principal_id = rolm.role_principal_id
LEFT JOIN sys.server_principals AS pri2
    ON rolm.member_principal_id = pri2.principal_id
WHERE prin.name = 'sysadmin';
```

### HAS_PERMS_BY_NAME function

The following `SELECT` statement reports your permissions. It relies on the built-in function [HAS_PERMS_BY_NAME](https://learn.microsoft.com/en-us/sql/t-sql/functions/has-perms-by-name-transact-sql).

Further, if you have the authority to temporarily *impersonate* other logins, you can uncomment the [EXECUTE AS](https://learn.microsoft.com/en-us/sql/t-sql/statements/execute-as-transact-sql) and `REVERT` statements, to see if other logins hold the `ALTER ANY EVENT SESSION` permission.

```sql
--EXECUTE AS LOGIN = 'LoginNameHere';
SELECT HAS_PERMS_BY_NAME(NULL, NULL, 'ALTER ANY EVENT SESSION');
--REVERT;
```

## Related content

- [Extended Events overview](<../extended_events/_index.md>)
- [Extended Events sessions](<../sql_server_extended_events_sessions.md>)
- [Extended Events targets](<../targets_for_extended_events_in_sql_server/_index.md>)
- [CREATE EVENT SESSION (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-event-session-transact-sql)
