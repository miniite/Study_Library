---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/hipaa_compliance"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/hipaa-compliance"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# HIPAA compliance for Lakebase

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/hipaa-compliance)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how Lakebase supports HIPAA, including the compliance security profile, shared responsibility for PHI, and the Business Associate Agreement.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/hipaa-compliance](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/hipaa-compliance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakebase supports workspaces with the [compliance security profile](<../26_Security_compliance/security_profile.md>) so that you can process regulated data, including protected health information (PHI) under the Health Insurance Portability and Accountability Act (HIPAA). This page explains what compliance support means for Lakebase, which compliance standards are supported, and how responsibility for PHI is shared. For the platform-wide HIPAA controls and requirements, see [HIPAA](<../26_Security_compliance/hipaa/_index.md>).

## Supported compliance standards

Lakebase is available for workspaces with the compliance security profile under the HIPAA standard and several other compliance standards, some of them only in specific regions. For the full list, see [Lakebase compliance](<data_protection.md#compliance>).

When a workspace uses the compliance security profile with the HIPAA standard, Lakebase enforces the controls required for HIPAA, including extended audit logging for database activity. For more about how audit events are captured and delivered, see [HIPAA audit logging](<hipaa_audit_logging.md>).

Note

HIPAA is the only compliance profile that enables extended audit logging for Lakebase. Other supported compliance standards don't currently apply Lakebase-specific audit behavior.

## Shared responsibility for PHI

Databricks and your organization share responsibility for keeping PHI protected in Lakebase. This section describes the responsibilities specific to Lakebase. For the platform-wide HIPAA shared responsibility model, see [Shared responsibility of HIPAA compliance](<../26_Security_compliance/hipaa/_index.md>).

### What Databricks provides

Databricks provides the compliant platform that Lakebase runs on, including:

- Infrastructure that meets HIPAA requirements when the workspace uses the [compliance security profile](<../26_Security_compliance/security_profile.md>).
- Encryption of data at rest and in transit.
- Audit logging for HIPAA-enabled projects, delivered to the audit log system table. See [HIPAA audit logging](<hipaa_audit_logging.md>).

### Your responsibilities

Your organization is responsible for how you handle PHI in your Lakebase databases:

- **Keep PHI out of metadata.** Do not put PHI in database object names, such as database, schema, table, or column names. These names can appear in audit logs and system metadata.
- **Keep PHI out of query text.** Audit logs can record statement text. Avoid embedding PHI as literal values in queries. Use parameterized queries where possible.
- **Keep PHI out of support tickets.** Do not include PHI in support requests, screenshots, or diagnostic output that you share with Databricks.
- **Configure access controls.** Grant database roles and permissions according to least privilege. See [Roles and permissions](<roles_permissions.md>).
- **Manage audit log retention.** Review and retain audit logs according to your compliance obligations. See [Audit log retention](<hipaa_audit_logging.md#retention>).

Important

Databricks cannot remove PHI that you place in object names or query text after the fact. Preventing PHI from entering these locations is your responsibility.

### Business Associate Agreement

Processing PHI under HIPAA requires a Business Associate Agreement (BAA). How the BAA applies depends on your cloud provider. For details, see [HIPAA](<../26_Security_compliance/hipaa/_index.md>).

## Next steps

- **Enable HIPAA compliance**: Turn on compliance support for your Lakebase projects. See [Enable HIPAA compliance](<enable_hipaa_compliance.md>).
- **HIPAA audit logging**: Understand how Lakebase captures, delivers, and records audit events. See [HIPAA audit logging](<hipaa_audit_logging.md>).
