---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/66_Account_level_services_Account_pro"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Account-level services - Account provisioning events

[← Account-level services - Service principal credentials events](<65_Account_level_services_Service_pri.md>) · [Account-level services - Billable usage events →](<67_Account_level_services_Billable_us.md>) · section 66/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 66/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This service is unavailable through Azure diagnostic settings. Enable the [audit log system table](<../audit_logs.md>) to access these events.

These events are logged at the account level. These events have to do with cloud configurations made by account admins in the account console.

#### Network configuration events

These events are related to network configuration, including network connectivity and network policies.

These events are logged under the `service_name` of `accountsManager`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `createNetworkConnectivityConfig` | Account admin created a network connectivity configuration. | - `network_connectivity_config` - `account_id` |
| `getNetworkConnectivityConfig` | Account admin requests details about a network connectivity configuration. | - `account_id` - `network_connectivity_config_id` |
| `listNetworkConnectivityConfigs` | Account admin lists all network connectivity configurations in the account. | - `account_id` |
| `deleteNetworkConnectivityConfig` | Account admin deleted a network connectivity configuration. | - `account_id` - `network_connectivity_config_id` |
| `createNetworkConnectivityConfigPrivateEndpointRule` | Account admin created a private endpoint rule. | - `account_id` - `network_connectivity_config_id` - `azure_private_endpoint_rule` |
| `getNetworkConnectivityConfigPrivateEndpointRule` | Account admin requests details about a private endpoint rule. | - `account_id` - `network_connectivity_config_id` - `rule_id` |
| `listNetworkConnectivityConfigPrivateEndpointRules` | Account admin lists all private endpoint rules under a network connectivity config. | - `account_id` - `network_connectivity_config_id` - `page_token` |
| `deleteNetworkConnectivityConfigPrivateEndpointRule` | Account admin deleted a private endpoint rule. | - `account_id` - `network_connectivity_config_id` - `rule_id` |
| `updateNetworkConnectivityConfigPrivateEndpointRule` | Account admin updated a private endpoint rule. | - `account_id` - `network_connectivity_config_id` - `rule_id` - `azure_private_endpoint_rule` |
| `createEndpoint` | Account admin created an [inbound PrivateLink endpoint for performance-intensive services](<../../26_Security_compliance/service_direct_privatelink/_index.md>). | - `account_id` - `endpoint` |
| `getEndpoint` | Account admin retrieved details for an [inbound PrivateLink endpoint for performance-intensive services](<../../26_Security_compliance/service_direct_privatelink/_index.md>). | - `account_id` - `endpoint_id` |
| `listEndpoints` | Account admin listed all [inbound PrivateLink endpoints for performance-intensive services](<../../26_Security_compliance/service_direct_privatelink/_index.md>) in the account. | - `account_id` |
| `deleteEndpoint` | Account admin deleted an [inbound PrivateLink endpoint for performance-intensive services](<../../26_Security_compliance/service_direct_privatelink/_index.md>). | - `account_id` - `endpoint_id` |
| `createNetworkPolicy` | Account admin created a network policy. | - `account_id` - `network_policy` |
| `getNetworkPolicy` | Account admin requests details about a network policy. | - `account_id` - `network_policy_id` |
| `listNetworkPolicies` | Account admin lists all network policies in the account. | - `account_id` |
| `updateNetworkPolicy` | Account admin updated a network policy. | - `account_id` - `network_policy_id` |
| `deleteNetworkPolicy` | Account admin deleted a network policy. | - `account_id` - `network_policy_id` |
| `getWorkspaceNetworkOption` | Account admin requests details about a workspace's network policies. | - `account_id` - `workspace_id` |
| `updateWorkspaceNetworkOption` | Account admin updated a workspace's network policy. | - `account_id` - `workspace_id` |
