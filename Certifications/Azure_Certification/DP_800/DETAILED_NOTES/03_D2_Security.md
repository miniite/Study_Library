# D2-A. Security in detail

[Index](00_Index.md) · [← Programmability](02_D1_Programmability_TSQL_AI_Tools.md) · [Next: Performance →](04_D2_Performance_Transactions.md) · [Short notes](../SHORT_NOTES/03_Domain2_Secure_Optimize_Deploy.md)

---

## 1. Layers

> 📂 **SQL / T-SQL notes:** [SQL Server security](../../../../TOOLS/SQL_Server/08_Operations/Security/_index.md) · [TDE vs application encryption](../../../../01_Databases_and_SQL/Database_Operations/Security_and_Access/Column-level_Access/TDE_vs_Application_Encryption.md)

```
Network (firewall, private endpoint, TLS)
└── Identity (Entra ID, managed identity)
    └── Authorisation (roles, GRANT/DENY, ownership chain)
        └── Data (RLS, masking, Always Encrypted, TDE)
            └── Detection (auditing, Defender)
```

---

## 2. Network

> 📂 **SQL / T-SQL notes:** not covered in the SQL / T-SQL folders.

| Option | What it does | Use when |
|---|---|---|
| Server firewall rule | IP range, all databases on the server | admin workstations |
| Database firewall rule (`sp_set_database_firewall_rule`) | IP range, one database | narrow access, travels with the database |
| "Allow Azure services" (0.0.0.0) | any Azure resource, **including other customers'** | avoid |
| Service endpoint / VNet rule | subnet traffic over the Azure backbone to the public endpoint | simple VNet restriction |
| Private endpoint | private IP inside your VNet | no public exposure, on-premises via VPN/ExpressRoute |

A private endpoint does **not** switch off the public endpoint: also set public network access to disabled. The server name must resolve to the private IP (private DNS zone). Set a minimum TLS version of 1.2 or higher. Connection policy: Redirect is faster, Proxy goes through the gateway on 1433.

---

## 3. Encryption and keys

> 📂 **SQL / T-SQL notes:** [SQL Server security](../../../../TOOLS/SQL_Server/08_Operations/Security/_index.md) · [TDE vs application encryption](../../../../01_Databases_and_SQL/Database_Operations/Security_and_Access/Column-level_Access/TDE_vs_Application_Encryption.md)

```
At rest      TDE: database key protected by a service-managed or customer-managed key (Key Vault)
In transit   TLS
In use       Always Encrypted (client encrypts; secure enclaves allow richer operations)
In database  column encryption: master key → certificate → symmetric key → data
```

Lost access to a customer-managed TDE key makes the database inaccessible: enable soft delete and purge protection on the vault.

### Rotating Always Encrypted keys

| Rotate | Re-encrypts data? | Outline |
|---|---|---|
| Column **master** key | no, only the CEK wrapper | add new CMK → add CEK value under new CMK → switch apps → drop old value → drop old CMK |
| Column **encryption** key | yes, every value | done by client tooling (SSMS or PowerShell) |

Rotate on schedule, on suspected compromise, or when people with key access leave. Deterministic encryption on string columns needs a `_BIN2` collation.

---

## 4. Masking and row-level security

> 📂 **SQL / T-SQL notes:** [SQL Server security](../../../../TOOLS/SQL_Server/08_Operations/Security/_index.md) · [Access control and auditing](../../../../01_Databases_and_SQL/Database_Operations/Security_and_Access/Column-level_Access/Database_Access_Control_and_Auditing.md)

```sql
ALTER TABLE dbo.Customer
  ALTER COLUMN Email ADD MASKED WITH (FUNCTION = 'email()');
GRANT UNMASK ON dbo.Customer(Email) TO SupportLead;
```

| | DDM | RLS | Column `DENY` |
|---|---|---|---|
| Hides | part of a value in output | whole rows | whole column |
| Can be guessed by filtering? | **yes** | no rows returned | no |
| Exempt | `UNMASK`, `db_owner` | nobody unless the predicate says so | owner |

RLS tips:
- Predicate is an inline TVF with `SCHEMABINDING`.
- Index the column the predicate filters on.
- Set the tenant with `sp_set_session_context @key = N'TenantID', @value = @t, @read_only = 1;` so it cannot be changed later in the session.
- `BLOCK` can be `AFTER INSERT`, `AFTER UPDATE`, `BEFORE UPDATE`, `BEFORE DELETE`.

---

## 5. Permissions

> 📂 **SQL / T-SQL notes:** [Privileges and roles](../../../../01_Databases_and_SQL/SQL_Language/SQL_Command_Types/Privileges_and_Roles.md) · [SQL Server security](../../../../TOOLS/SQL_Server/08_Operations/Security/_index.md)

```
GRANT   allow
DENY    block (wins over role grants)
REVOKE  remove an earlier GRANT or DENY
```

### Ownership chaining

```
App ─ EXECUTE ─► proc (owner dbo) ─► table (owner dbo)     table permission NOT checked
                 proc (owner dbo) ─► table (owner other)   chain broken → permission checked
```
- Lets you grant `EXECUTE` on procedures with no table rights.
- Dynamic SQL breaks the chain: use `EXECUTE AS` or module signing.

| `EXECUTE AS` | Runs as |
|---|---|
| `CALLER` (default) | the person calling |
| `OWNER` | current owner of the module |
| `SELF` | whoever created or altered it |
| `'user'` | that user |

Ad hoc: `EXECUTE AS USER = 'x'; ... REVERT;` is the quick way to test permissions and RLS.

| Fixed role | Gives |
|---|---|
| `db_datareader` / `db_datawriter` | read / write all tables |
| `db_ddladmin` | change schema |
| `db_owner` | everything in the database |

---

## 6. Securing model, REST, GraphQL and MCP endpoints

> 📂 **SQL / T-SQL notes:** [sp_invoke_external_rest_endpoint](../../../../TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sp_invoke_external_rest_endpoint_transact_sql/_index.md) · [Managed identity](../../../../TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/managed_identity.md) · [Database scoped credential](../../../../TOOLS/SQL_Server/08_Operations/Security/create_database_scoped_credential_transact_sq/_index.md)

```
Caller ──► endpoint
├── identity    managed identity, Entra token (no keys in code)
├── stored auth DATABASE SCOPED CREDENTIAL (name must match the URL)
├── who may use EXECUTE ANY EXTERNAL ENDPOINT + REFERENCES on the credential
├── network     private endpoint, firewall, API Management in front
└── exposure    only needed entities and actions; audit calls
```

| Endpoint | Main controls |
|---|---|
| Model (Azure OpenAI) | managed identity with an Azure role, private endpoint, `EXECUTE` on the external model |
| REST (DAB) | authentication provider, role permissions, field exclude, row policy, CORS |
| GraphQL (DAB) | same, plus introspection off and query depth limit in production |
| MCP server | least-privilege database user, read-only tools, authenticated transport, no secrets in `mcp.json` |

---

## 7. Auditing

> 📂 **SQL / T-SQL notes:** [Access control and auditing](../../../../01_Databases_and_SQL/Database_Operations/Security_and_Access/Column-level_Access/Database_Access_Control_and_Auditing.md) · [SQL Server security](../../../../TOOLS/SQL_Server/08_Operations/Security/_index.md)

```
Azure SQL auditing
├── scope        server policy (all current and future databases) | database policy
│                both on = both write, side by side
├── destination  Storage account | Log Analytics | Event Hubs
└── read         fn_get_audit_file · KQL · consumer of the hub
```

| Action group | Captures |
|---|---|
| `BATCH_COMPLETED_GROUP` | every batch and its text |
| `SUCCESSFUL_DATABASE_AUTHENTICATION_GROUP` | successful sign-ins |
| `FAILED_DATABASE_AUTHENTICATION_GROUP` | failed sign-ins |
| `DATABASE_PERMISSION_CHANGE_GROUP` | grant, deny, revoke |
| `DATABASE_ROLE_MEMBER_CHANGE_GROUP` | role membership |

Retention that nobody can shorten: immutable blob storage with a time-based policy. Managed Instance uses server audit objects in T-SQL (`CREATE SERVER AUDIT`).

---

## 8. Microsoft Defender for Databases

> 📂 **SQL / T-SQL notes:** not covered in the SQL / T-SQL folders.

| Part | Answers |
|---|---|
| Threat protection | "is someone attacking now?" SQL injection, anomalous sign-in, unusual export |
| Vulnerability assessment | "what is configured badly?" findings, baselines, remediation |

Enable at subscription scope so new servers are covered. Route alerts to email, Microsoft Sentinel or Logic Apps; use suppression rules for expected noise.
