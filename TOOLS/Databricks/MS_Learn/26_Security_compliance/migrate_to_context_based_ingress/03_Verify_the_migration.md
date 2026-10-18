---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/migrate_to_context_based_ingress/03_Verify_the_migration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/migrate-to-context-based-ingress"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate workspace IP access lists to context-based ingress - Verify the migration

[← Use the migration tool](<02_Use_the_migration_tool.md>) · [overview ↑](<_index.md>) · section 3/3 of [Migrate workspace IP access lists to context-based ingress](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Use the Databricks Labs migrate-ip-acls CLI tool to migrate existing workspace IP access lists to a context-based ingress policy.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/migrate-to-context-based-ingress](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/migrate-to-context-based-ingress); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After the tool creates and attaches the policy, confirm that it behaves as expected before you rely on it:

1. In the account console, click **Workspaces**, select the workspace, and confirm that the generated policy is listed under **Network Policy**.
2. If you created the policy in dry-run mode, generate typical workspace traffic, then review the denial logs to confirm the converted rules match your intended access. When the rules are correct, switch the policy to enforced mode. See [Set the enforcement mode](<../manage_ingress_workspace/_index.md>).

Denial logs are stored in the `system.access.inbound_network` table in Unity Catalog. Dry-run denials appear with a `DRY_RUN_DENIAL` value in the `access_type` column, and enforced denials appear as `DROP`. See [Check denial logs](<../manage_ingress_workspace/_index.md>).

## Migration tool limitations

The migration tool does not support the following configurations:

- **An existing restrictive context-based ingress policy is already assigned to the workspace.** If the tool is configured to create and assign a new policy, it aborts if the workspace already has an assigned policy containing enforced or dry-run ingress rules. An allow-all baseline policy does not trigger this check.

## Next steps

| Resource | Description |
| --- | --- |
| [Manage workspace context-based ingress policies](<../manage_ingress_workspace/_index.md>) | To tune the generated policy, add or edit rules, or change enforcement modes. |
| [Context-based ingress control](<../context_based_ingress/_index.md>) | To learn how context-based ingress evaluates requests. |
