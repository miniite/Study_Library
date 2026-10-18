---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/serverless_private_link/06_Configure_Private_Link_to_Azure_Ap"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/serverless-private-link"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure private connectivity to Azure resources - Configure Private Link to Azure App Gateway v2 (Azure China)

[← Set up private endpoints using the account console (Azure China)](<05_Set_up_private_endpoints_using_the.md>) · [overview ↑](<_index.md>) · section 6/6 of [Configure private connectivity to Azure resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn about configuring Azure Private Link for serverless communication to Azure services
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/serverless-private-link](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/serverless-private-link); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you're configuring Private Link to an Azure App Gateway v2 resource, you must use the network connectivity configurations REST API instead of the account console UI. Azure App Gateway v2 requires additional parameters: resource ID, group ID, and domain names.

1. Use the following API call to create a private endpoint rule with domain name configuration:

   ```bash
   curl --location 'https://accounts.databricks.azure.cn/api/2.0/accounts/<ACCOUNT_ID>/network-connectivity-configs/<NCC_ID>/private-endpoint-rules' \
   --header 'Content-Type: application/json' \
   --header 'Authorization: Bearer <TOKEN>' \
   --data '{
      "domain_names": [
         "<YOUR_DOMAIN_HERE>"
      ],
      "resource_id": "<YOUR_APP_GATEWAY_RESOURCE_ID_HERE>",
      "group_id": "<GROUP_ID>"
   }'
   ```
2. If you need to modify the domain names for an existing private endpoint rule, use the following PATCH request:

   ```bash
   curl --location --request PATCH 'https://accounts.databricks.azure.cn/api/2.0/accounts/<ACCOUNT_ID>/network-connectivity-configs/<NCC_ID>/private-endpoint-rules/<PRIVATE_ENDPOINT_RULE_ID>?update_mask=domain_names' \
   --header 'Content-Type: application/json' \
   --header 'Authorization: Bearer <TOKEN>' \
   --data '{
      "domain_names": [
         "<YOUR_DOMAIN_HERE>"
      ]
   }'
   ```
3. To list, view, or delete App Gateway private endpoint rules, use the standard network connectivity configurations API operations documented in the [Network connectivity configurations API](https://docs.databricks.com/api/account/networkconnectivity).

## Restart serverless compute plane resources and test the connection (Azure China)

1. Wait five more minutes for the changes to propagate.
2. Restart any running serverless compute plane resources in the workspaces that your NCC is attached to. If you don't have any running serverless compute plane resources, start one now.
3. Confirm that all resources start successfully.
4. Run at least one query on your data source to confirm that the serverless SQL warehouse can reach your data source.

## Next steps (Azure China)

| Resource | Description |
| --- | --- |
| [Manage private endpoint rules](<../manage_private_endpoint_rules.md>) | Update, review, and remove private endpoint rules. |
| [Serverless compute plane networking](<../serverless_network_security.md>) | Learn about network security options for serverless compute. |
