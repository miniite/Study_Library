---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/enable_hipaa_compliance"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/enable-hipaa-compliance"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable HIPAA compliance

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/enable-hipaa-compliance)

<!-- explainer:start -->
> **From Microsoft Learn** - Enable HIPAA compliance for Lakebase projects in workspaces that use the compliance security profile.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/enable-hipaa-compliance](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/enable-hipaa-compliance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to enable HIPAA compliance for Lakebase projects. HIPAA compliance applies to workspaces that use the [compliance security profile](<../26_Security_compliance/security_profile.md>) with the HIPAA standard, and it enforces extended audit logging for your databases.

## Prerequisites

- A workspace configured at the workspace level with the [compliance security profile](<../26_Security_compliance/security_profile.md>) and the HIPAA compliance standard. For the enablement steps, see [Enable HIPAA compliance controls](<../26_Security_compliance/hipaa/_index.md>).
- Lakebase projects running Postgres 16, 17, or 18.

## Enable HIPAA for a workspace

Enablement is automatic. When a workspace uses the compliance security profile with the HIPAA standard, Lakebase enforces HIPAA controls, including extended audit logging, for projects in that workspace. You do not take a separate action in the Lakebase UI, API, or CLI to turn on HIPAA audit logging.

## Restart existing projects

If you enable HIPAA on a workspace that already has running Lakebase projects, those projects must restart before they enforce HIPAA audit logging. Databricks does not automatically restart running instances for you.

To apply HIPAA audit logging to an existing project, [restart its compute](<manage_computes/_index.md>). Until the compute restarts, the project continues to run without the HIPAA audit configuration.

Note

New projects created in a HIPAA-enabled workspace enforce HIPAA audit logging from the start. Only projects that were already running when HIPAA was enabled require a restart.

## Verify audit logging

After you enable HIPAA and restart affected projects, confirm that audit events are being delivered. See [Query audit logs](<hipaa_audit_logging.md#query>).

## Next steps

- **HIPAA audit logging**: Understand what Lakebase logs, how to query it, and the record fields. See [HIPAA audit logging](<hipaa_audit_logging.md>).
- **HIPAA compliance**: Supported standards and shared responsibility. See [HIPAA compliance for Lakebase](<hipaa_compliance.md>).
