---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/migrate_to_context_based_ingress/01_Requirements_How_the_migration_too"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/migrate-to-context-based-ingress"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate workspace IP access lists to context-based ingress - Requirements + How the migration tool works

[← overview](<_index.md>) · [Use the migration tool →](<02_Use_the_migration_tool.md>) · section 1/3 of [Migrate workspace IP access lists to context-based ingress](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Use the Databricks Labs migrate-ip-acls CLI tool to migrate existing workspace IP access lists to a context-based ingress policy.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/migrate-to-context-based-ingress](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/migrate-to-context-based-ingress); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- You must be a **workspace admin** on the workspace you migrate. Reading workspace IP access lists requires workspace admin permissions.
- You must be an **account admin**. Creating and attaching network policies requires account admin permissions.

- Context-based ingress requires the [Premium tier](https://databricks.com/product/pricing/platform-addons).

Review [Migration tool limitations](#migration-tool-limitations) before you start, because the tool can't migrate every workspace.

Note

Policy changes typically take 10 to 15 minutes to take effect. During this window, enforcement might be inconsistent as the change propagates. Allow for this delay before you rely on the migrated policy.

The migration tool performs the following steps:

1. Authenticates to the selected workspace using your workspace admin permissions and to the Azure Databricks account using your account admin permissions.
2. Performs pre-migration checks to determine whether the workspace can be migrated safely.
3. Asks you to provide a policy name for the generated network policy.
4. Reads the workspace's enabled IP access lists.
   1. Each enabled **allow list** is converted to a context-based ingress **allow rule** in the generated network policy.
   2. Each enabled **block list** is converted to a context-based ingress **deny rule** in the generated network policy.
   3. Existing IP access list labels are preserved.
   4. Disabled individual lists are not migrated and are reported for review.
   5. If the workspace has only block lists, the tool adds a catch-all allow rule so the generated context-based ingress policy preserves the existing IP access list behavior.
5. Copies the egress configuration from the network policy currently attached to the workspace, to the generated network policy. If the workspace does not have an explicitly assigned policy, the tool uses the account's baseline `default-policy`.
6. Displays the generated network policy for you to review.
7. If configured with `--export`, the tool writes JSON and Terraform representations of the proposed policy.
8. If `--create-policy` is enabled, the tool creates the new network policy.
9. If `--auto-assign` is enabled, the tool attaches the generated policy to the selected workspace. Because a workspace has one network policy assignment, this replaces the workspace's previous policy assignment.
10. If `--disable-existing-ip-acls` is specified, the tool disables workspace IP access list enforcement after the new enforced policy is successfully created and attached. The existing IP access lists are preserved, but are no longer enforced.

`--auto-assign` is enabled by default. `--disable-existing-ip-acls` is disabled by default.

While workspace IP access lists remain enabled, they continue to be evaluated together with context-based ingress. A request must satisfy both controls.


