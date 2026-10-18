---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/customer_managed_key_managed_services_azure/05_Rotate_the_key_at_a_later_time"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-services-azure/customer-managed-key-managed-services-azure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable customer-managed keys for managed services - Rotate the key at a later time

[← Step 4 (optional): Re-import notebooks](<04_Step_4_optional_Re_import_notebook.md>) · [Troubleshooting →](<06_Troubleshooting.md>) · section 5/6 of [Enable customer-managed keys for managed services](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to configure your own keys (customer-managed keys) for Azure Databricks managed services data in the control plane (notebooks, secrets, Databricks SQL queries, and Databricks SQL query history).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-services-azure/customer-managed-key-managed-services-azure](https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-services-azure/customer-managed-key-managed-services-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you are already using a customer-managed key for managed services, you can update the workspace with a new key version, or an entirely new key. This is called *key rotation*.

1. Create a new key or rotate your existing key in the key vault. See [Step 1: Set up a key vault](#vault).

   Ensure the new key has the proper permissions.
2. Confirm that your template has the correct API version. It must be equal to or higher than `2021-04-01-preview`.
3. Update the workspace with your new key using the portal, CLI, or PowerShell. See [Step 3: Add a key to a workspace](#deploy) and follow instructions for workspace update. Be sure that you use the same values for the resource group name and the workspace name so it updates the existing workspace, rather than creating a new workspace. Other than changes in the key-related parameters, use the same parameters that were used for creating the workspace.

   Important

   If you rotate the key, you must keep the old key available for 24 hours.
4. Optionally [export and re-import existing notebooks](#refresh-notebooks) to ensure that all your existing notebooks use your new key.
