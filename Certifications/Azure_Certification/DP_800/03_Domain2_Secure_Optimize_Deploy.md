---
id: "Certifications/Azure_Certification/DP_800/03_Domain2_Secure_Optimize_Deploy"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/DP_800"
tools: ["Azure", "SQL_Server"]
source: "https://youtu.be/jP38-a-waQA?t=1403"
license: "Microsoft Reactor sessions and study guide (c) Microsoft - personal study notes, do not redistribute"
---

# Domain 2: Secure, Optimize, and Deploy (35-40 %)

[↑ DP-800 hub](<_index.md>) · [← Domain 1](<02_Domain1_Design_and_Develop.md>) · [Domain 3 →](<04_Domain3_AI_Capabilities.md>)

<!-- explainer:start -->
> The largest-by-weight (tied with Domain 1) area: take the solution to production. Security and compliance, performance tuning and concurrency, CI/CD with SQL Database Projects, and Azure integration (Data API builder, monitoring, change capture).
>
> Sources: official study guide; [Exam Tour, Module 2](https://youtu.be/jP38-a-waQA?t=1403) (Reactor, 2026-05-05).
<!-- explainer:end -->

Tour framing: security is "no longer one feature"; you must know **which feature fits which situation** and how it affects users, applications and operations.

## 2.1 Implement data security and compliance

**Official skills:** encryption (**Always Encrypted**, column-level); **Dynamic Data Masking**; **Row-Level Security**; object-level permissions; secure access incl. **passwordless**; auditing; secure **model endpoints** (Managed Identity); secure **GraphQL, REST and MCP** endpoints.

| Feature | What it does | Pick it when |
|---|---|---|
| **Always Encrypted** | client-side encryption of sensitive columns; the engine (and admins) never see plaintext. Setup: column master key (e.g. in **Azure Key Vault**) -> **column encryption key protected by the CMK** -> encrypt column | protect data even from DBAs |
| Column-level encryption | cryptographic functions/keys inside the engine | targeted encryption, engine can decrypt |
| **Dynamic Data Masking** | masks values in results for non-privileged users | hide part of a value (email, card) without changing data |
| **Row-Level Security** | security policy + predicate filters rows by user/app context | multi-tenant or per-user row visibility |
| Object-level permissions | GRANT/DENY/roles on tables, views, procedures | least privilege; views and procs as the access surface |
| Passwordless / Managed Identity | Entra ID auth, no secrets in connection strings | app-to-DB and DB-to-model-endpoint |
| Auditing | audit trail; for tamper-proof retention use **immutable blob storage** | compliance (sample question) |

Principle repeated in the AI section: **user permissions are always honoured**; RLS, masking and object permissions still apply when an AI model/endpoint is involved.

**Library notes:** [TDE vs application encryption](<../../../01_Databases_and_SQL/Database_Operations/Security_and_Access/Column-level_Access/TDE_vs_Application_Encryption.md>) · [Access control and auditing](<../../../01_Databases_and_SQL/Database_Operations/Security_and_Access/Column-level_Access/Database_Access_Control_and_Auditing.md>) · [Privileges and roles](<../../../01_Databases_and_SQL/SQL_Language/SQL_Command_Types/Privileges_and_Roles.md>) · [Federated database identity](<../../../01_Databases_and_SQL/Database_Operations/Security_and_Access/Column-level_Access/Federated_Database_Identity.md>) · [SQL Server security (credentials, ledger digests)](<../../../TOOLS/SQL_Server/08_Operations/Security/_index.md>) · [Data governance and security](<../../../05_Data_Governance_and_Security/_index.md>)

## 2.2 Optimize database performance

**Official skills:** recommend configurations; preserve integrity with **isolation levels and concurrency controls**; evaluate queries with **execution plans, DMVs, Query Store, Query Performance Insight**; resolve **blocking and deadlocks**.

- "A working query is not always a good query": it may collapse as data grows.
- **Query Store**: plan and runtime history, regression detection, plan forcing. **Execution plans**: expensive operators, missing indexes, bad estimates. **DMVs**: what is happening *now*. **Query Performance Insight**: Azure SQL portal view of top resource consumers.
- **Isolation**: **READ COMMITTED SNAPSHOT (RCSI)** is the Azure SQL Database default and uses row versioning so readers do not block writers (sample question). Know SNAPSHOT vs RCSI vs SERIALIZABLE and the blocking/deadlock trade-offs.
- **Service tiers** (sample question): need I/O latency under ~2 ms plus a free read-only replica for reporting -> **Business Critical** (not Hyperscale, not General Purpose).

**Library notes:** [Reading execution plans](<../../../01_Databases_and_SQL/Query_Performance/Execution_Plans/Reading_Execution_Plans.md>) · [Diagnosing query regressions](<../../../01_Databases_and_SQL/Query_Performance/Execution_Plans/Diagnosing_Query_Regressions.md>) · [Statistics and sargability](<../../../01_Databases_and_SQL/Query_Performance/Execution_Plans/Statistics_and_Sargability.md>) · [Query Store](<../../../TOOLS/SQL_Server/04_Query_Processing/Query_Store/_index.md>) · [Execution plans (SQL Server)](<../../../TOOLS/SQL_Server/04_Query_Processing/Execution_Plans/_index.md>) · [DMVs](<../../../TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Dynamic_Management_Views/_index.md>) · [Isolation levels in transactions](<../../../01_Databases_and_SQL/Transactions_and_Concurrency/ACID_Transactions/Isolation_Levels_in_Transactions.md>) · [Isolation and row versioning](<../../../TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning/_index.md>) · [MVCC](<../../../01_Databases_and_SQL/Transactions_and_Concurrency/Locking/MVCC.md>) · [Blocking analysis](<../../../TOOLS/SQL_Server/05_Concurrency/Blocking_Analysis/_index.md>) · [Deadlock causes and diagnosis](<../../../01_Databases_and_SQL/Transactions_and_Concurrency/Deadlocks/Deadlock_Causes_and_Diagnosis.md>) · [Database health signals](<../../../01_Databases_and_SQL/Database_Operations/Monitoring/Database_Health_Signals.md>)

## 2.3 Implement CI/CD with SQL Database Projects

**Official skills:** testing strategy (unit + integration); reference/static data in source control; create, build, validate models with **SQL Database Projects incl. SDK-style**; source control config; branching, PRs, conflict resolution; **secrets management**; **schema drift** detection; update a project and deploy; **pipeline controls** (branch policies, approvals, code owners).

- Principle: treat the schema like application code: define it in a project, keep it in Git, deploy through a **repeatable pipeline** (review, test, roll forward) instead of manual production changes.
- Build output is a **DACPAC**; schema compare shows drift between project and database.
- **GitHub Actions**: the `azure/sql-action` deploys a DACPAC to Azure SQL and can configure the runner's firewall rule (sample question).
- **Database unit tests**: a test expecting an error uses the `[ExpectedSqlException]` attribute (sample question).
- Secrets stay out of the repo (Key Vault / GitHub secrets); protect pipelines with branch policies, approvals, CODEOWNERS.

**Library notes:** [Schema migration strategy](<../../../01_Databases_and_SQL/Database_Operations/Migrations/Concurrent_Index_Builds/Schema_Migration_Strategy.md>) · [SQL Server development standards](<../../../TOOLS/SQL_Server/08_Operations/Development_Standards/_index.md>) · [Secrets in Actions](<../../../TOOLS/Git_and_GitHub/GitHub_Actions/Secrets_in_Actions.md>) · [GITHUB_TOKEN permissions](<../../../TOOLS/Git_and_GitHub/GitHub_Actions/GITHUB_TOKEN_Permissions.md>) · [Reusable workflows](<../../../TOOLS/Git_and_GitHub/GitHub_Actions/Reusable_Workflows.md>) · [Pinning third-party actions](<../../../TOOLS/Git_and_GitHub/GitHub_Actions/Pinning_Third-party_Actions.md>)

## 2.4 Integrate SQL solutions with Azure services

**Official skills:** **Data API builder (DAB)** configuration files; entities for REST/GraphQL (caching, pagination, search, filtering); expose tables, views and stored procedures (GraphQL relationships); DAB deployment; **Azure Monitor** (Application Insights, Log Analytics); handle changes with **CES, CDC, Change Tracking, Azure Functions SQL trigger binding, Logic Apps**.

- **DAB** exposes SQL objects as REST and GraphQL endpoints from a JSON config; a cost-efficient, auto-scaling host is **Azure Container Apps** (not AKS or VMs, per the sample question).
- **Change capture choice**: audit every change with history -> **CDC**; lighter "which rows changed" -> **Change Tracking**; push streaming -> **Change Event Streaming (CES)**; event-driven app code -> **Azure Functions SQL trigger binding** or **Logic Apps**. The same list reappears in Domain 3 as ways to *keep embeddings fresh*.
- Deployment options to compare: Azure SQL Database, Managed Instance, SQL Server on Azure VM, SQL database in Fabric, hybrid.
- **Key Vault** removes passwords/secrets from config; **Azure Monitor + diagnostic settings** give visibility.

**Library notes:** [Azure and hybrid operations](<../../../TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/_index.md>) · [Azure tool hub](<../../../TOOLS/Azure/_index.md>) · [Docker](<../../../TOOLS/Docker/_index.md>) (container hosting basics)

## Self-check

1. Which feature protects a column even from administrators? *(Always Encrypted.)*
2. After creating the column master key in Key Vault, what is next? *(Create the column encryption key protected by the CMK.)*
3. Default isolation in Azure SQL Database? *(READ COMMITTED SNAPSHOT.)*
4. CDC vs Change Tracking vs CES in one line each?
5. What builds and what deploys a database project? *(Build -> DACPAC; deploy via `azure/sql-action` or SqlPackage.)*
