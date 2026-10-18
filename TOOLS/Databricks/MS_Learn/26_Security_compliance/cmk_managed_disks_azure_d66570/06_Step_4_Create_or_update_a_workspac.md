---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/cmk_managed_disks_azure_d66570/06_Step_4_Create_or_update_a_workspac"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-managed-disks-azure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure customer-managed keys for Azure managed disks - Step 4: Create or update a workspace - Use the Azure CLI (no template)

[← Step 4: Create or update a workspace - Use the Azure portal (no template)](<05_Step_4_Create_or_update_a_workspac.md>) · [Step 4: Create or update a workspace - Use Powershell (no template) →](<07_Step_4_Create_or_update_a_workspac.md>) · section 6/10 of [Configure customer-managed keys for Azure managed disks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/10)** - Learn how to configure your own keys (customer-managed keys) for Azure managed disk encryption.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-managed-disks-azure](https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-managed-disks-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For both new and updated workspaces, add these parameters to your command:

- `disk-key-name`: Name of the key
- `disk-key-vault`: Name of the vault
- `disk-key-version`: Key version. Use the specific key version and not `latest`.
- `disk-key-auto-rotation`: Enable auto-rotation of the key (`true` or `false`). This is an optional field. The default is `false`.

In the following commands, use the vault URI value from the response in the previous step in place of `<key-vault-uri>`. Additionally, the key name and key version values can be found within the `kid` value in the response from the previous step.

1. Create or update a workspace:

   - Example creating a workspace using these managed disk parameters:

     ```bash
     az databricks workspace create --name <workspace-name> \
     --resource-group <resource-group-name> \
     --location <location> \
     --sku premium --disk-key-name <key-name> \
     --disk-key-vault <key-vault-uri> \
     --disk-key-version <key-version> \
     --disk-key-auto-rotation <true-or-false>
     ```
   - Example updating a workspace using these managed disk parameters:

     ```bash
     az databricks workspace update \
     --name <workspace-name> \
     --resource-group <resource-group-name> \
     --disk-key-name <key-name> \
     --disk-key-vault <key-vault-uri> \
     --disk-key-version <key-version> \
     --disk-key-auto-rotation <true-or-false>
     ```

   In the output of either of these commands, there is a `managedDiskIdentity` object. Save the value of the `principalId` property within this object. That is used in a later step as the principal ID.
2. Grant the Key Vault Crypto Service Encryption User role to the Azure Databricks managed disk identity on your key vault:

   ```bash
   az keyvault role assignment create \
                           --role "Key Vault Crypto Service Encryption User"  \
                          --assignee <workspace-managed-disk-identity-principal-id>
   ```

Note

If your key vault is using access policies instead of RBAC, use the following command:

```bash
az keyvault set-policy \
--name <key-vault-name> \
--object-id <principal-id> \
--key-permissions get wrapKey unwrapKey
```
