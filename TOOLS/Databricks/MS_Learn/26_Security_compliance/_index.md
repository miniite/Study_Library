---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
level: 4
type: "topic"
tools: ["Databricks"]
---

# Security compliance

[↑ Microsoft Learn: Azure Databricks](<../_index.md>)

<!-- explainer:start -->
> **Security compliance** - 103 Microsoft Learn pages on Azure Databricks. Overview/concept pages first, then tutorials, how-tos, reference.
<!-- explainer:end -->

| # | Note | Type | Parts |
|---|---|---|---|
| 1 | [Authentication and access control](<auth.md>) | overview | 1 |
| 2 | [Role-based access control (RBAC)](<rbac.md>) | overview | 1 |
| 3 | [Users to Azure Databricks networking](<front_end.md>) | overview | 1 |
| 4 | [Serverless compute plane networking](<serverless_network_security.md>) | overview | 1 |
| 5 | [Classic compute plane networking](<classic.md>) | overview | 1 |
| 6 | [Manage IP access lists](<ip_access_list.md>) | overview | 1 |
| 7 | [Data security and encryption](<keys.md>) | overview | 1 |
| 8 | [Compliance](<privacy.md>) | overview | 1 |
| 9 | [Use RBAC with ABAC](<abac_interaction/_index.md>) | concept-article | 3 |
| 10 | [Network reference architecture overview](<deployment_architecture.md>) | concept-article | 1 |
| 11 | [Managed security](<managed_security.md>) | concept-article | 1 |
| 12 | [Hardened connectivity](<hardened_connectivity/_index.md>) | concept-article | 3 |
| 13 | [Isolated environment](<isolated_environment/_index.md>) | concept-article | 3 |
| 14 | [Data exfiltration protection](<data_exfiltration_protection.md>) | concept-article | 1 |
| 15 | [Private Link concepts](<privatelink_concepts/_index.md>) | concept-article | 7 |
| 16 | [Understand Databricks networking costs](<cost_management.md>) | concept-article | 1 |
| 17 | [Configure domain name firewall rules](<firewall_rules.md>) | concept-article | 1 |
| 18 | [Context-based network policies](<context_based_policies.md>) | concept-article | 1 |
| 19 | [Context-based ingress control](<context_based_ingress/_index.md>) | concept-article | 4 |
| 20 | [What is serverless egress control?](<network_policies.md>) | concept-article | 1 |
| 21 | [Customer-managed keys for encryption](<customer_managed_keys.md>) | concept-article | 1 |
| 22 | [Customer-managed keys for managed services](<cmk_managed_services_azure.md>) | concept-article | 1 |
| 23 | [Credential redaction](<redaction.md>) | concept-article | 1 |
| 24 | [External secrets in Unity Catalog](<external_secrets.md>) | concept-article | 1 |
| 25 | [Compliance security profile](<security_profile.md>) | concept-article | 1 |
| 26 | [Cloud Computing Compliance Criteria Catalog (C5)](<c5/_index.md>) | concept-article | 2 |
| 27 | [Canada Protected B](<cccs_medium_protected_b/_index.md>) | concept-article | 2 |
| 28 | [HIPAA](<hipaa/_index.md>) | concept-article | 3 |
| 29 | [HITRUST](<hitrust/_index.md>) | concept-article | 2 |
| 30 | [Infosec Registered Assessors Program (IRAP)](<irap/_index.md>) | concept-article | 2 |
| 31 | [Information system Security Management and Assessment Program (ISMAP)](<ismap/_index.md>) | concept-article | 2 |
| 32 | [Korean Financial Security Institute (K-FSI) compliance controls](<k_fsi/_index.md>) | concept-article | 2 |
| 33 | [PCI DSS v4.0](<pci/_index.md>) | concept-article | 2 |
| 34 | [Trusted Information Security Assessment Exchange (TISAX)](<tisax/_index.md>) | concept-article | 2 |
| 35 | [UK Cyber Essentials Plus](<uk_cyber_essentials_plus/_index.md>) | concept-article | 2 |
| 36 | [Enhanced security monitoring](<enhanced_security_monitoring/_index.md>) | concept-article | 3 |
| 37 | [Tutorial: Create and use a Databricks secret](<example_secret_workflow.md>) | tutorial | 1 |
| 38 | [Security and compliance](<security.md>) | landing-page | 1 |
| 39 | [Automatically provision users (JIT)](<jit.md>) | how-to | 1 |
| 40 | [Manage entitlements](<entitlements.md>) | how-to | 1 |
| 41 | [Migrate workspace entitlement control](<system_group_entitlements_migration/_index.md>) | how-to | 5 |
| 42 | [Monitor and revoke personal access tokens](<tokens/_index.md>) | how-to | 5 |
| 43 | [Manage personal access token permissions](<api_access_permissions.md>) | how-to | 1 |
| 44 | [Switch roles](<switch_roles.md>) | how-to | 1 |
| 45 | [Model exclusive access](<exclusive_access/_index.md>) | how-to | 3 |
| 46 | [Workspace asset sharing controls](<sharing_controls.md>) | how-to | 1 |
| 47 | [Networking](<network.md>) | landing-page | 1 |
| 48 | [Data exfiltration protection architecture](<architecture/_index.md>) | reference-architecture | 5 |
| 49 | [Connect to on-premises resources using an SSH reverse tunnel](<ssh_reverse_tunnel/_index.md>) | how-to | 5 |
| 50 | [Configure inbound Private Link for workspaces](<front_end_private_connect/_index.md>) | how-to | 15 |
| 51 | [Configure inbound Private Link for account-level resources](<front_end_private_connect_account.md>) | how-to | 1 |
| 52 | [Configure inbound Private Link for performance-intensive services](<service_direct_privatelink/_index.md>) | how-to | 2 |
| 53 | [Configure private connectivity to Azure resources](<serverless_private_link/_index.md>) | how-to | 6 |
| 54 | [Configure private connectivity to resources in your VNet](<pl_to_internal_network.md>) | how-to | 1 |
| 55 | [Manage private endpoint rules](<manage_private_endpoint_rules.md>) | how-to | 1 |
| 56 | [Private network gateway](<private_network_gateway.md>) | how-to | 1 |
| 57 | [Configure a private network gateway](<configure_private_network_gateway/_index.md>) | how-to | 4 |
| 58 | [Deploy Azure Databricks in your Azure virtual network (VNet injection)](<vnet_inject/_index.md>) | how-to | 5 |
| 59 | [Peer virtual networks](<vnet_peering.md>) | how-to | 1 |
| 60 | [Connect your Azure Databricks workspace to your on-premises network](<on_prem_network/_index.md>) | how-to | 2 |
| 61 | [Custom DNS best practices for Azure Databricks workspace virtual networks](<custom_dns/_index.md>) | how-to | 4 |
| 62 | [Configure classic compute plane private connectivity to Azure Databricks](<private_link_standard/_index.md>) | how-to | 4 |
| 63 | [User-defined route settings for Azure Databricks](<udr.md>) | how-to | 1 |
| 64 | [Update workspace network configuration](<update_workspaces.md>) | how-to | 1 |
| 65 | [Enable secure cluster connectivity](<secure_cluster_connectivity/_index.md>) | how-to | 4 |
| 66 | [Harden intra-VNet network security group (NSG) rules for Azure Databricks](<harden_nsg_rule_100.md>) | how-to | 1 |
| 67 | [Manage workspace context-based ingress policies](<manage_ingress_workspace/_index.md>) | how-to | 2 |
| 68 | [Manage account context-based ingress policies](<manage_ingress_account.md>) | how-to | 1 |
| 69 | [Manage network policies for serverless egress control](<manage_network_policies/_index.md>) | how-to | 7 |
| 70 | [Cross-workspace access](<cross_workspace_access.md>) | how-to | 1 |
| 71 | [Migrate workspace IP access lists to context-based ingress](<migrate_to_context_based_ingress/_index.md>) | how-to | 3 |
| 72 | [Configure IP access lists for workspaces](<ip_access_list_workspace.md>) | how-to | 1 |
| 73 | [Configure IP access lists for the account console](<ip_access_list_account.md>) | how-to | 1 |
| 74 | [Configure Azure virtual network service endpoint policies for storage access from classic compute](<service_endpoints.md>) | how-to | 1 |
| 75 | [Enable firewall support for your workspace storage account](<firewall_support/_index.md>) | how-to | 6 |
| 76 | [Configure a firewall for serverless compute access](<serverless_firewall_config/_index.md>) | how-to | 2 |
| 77 | [Customer-managed keys for Azure managed disks](<cmk_managed_disks_azure.md>) | landing-page | 1 |
| 78 | [Configure customer-managed keys for Azure managed disks](<cmk_managed_disks_azure_d66570/_index.md>) | how-to | 10 |
| 79 | [Configure HSM customer-managed keys for Azure managed disks](<cmk_hsm_managed_disks_azure/_index.md>) | how-to | 3 |
| 80 | [Enable customer-managed keys for managed services](<customer_managed_key_managed_services_azure/_index.md>) | how-to | 6 |
| 81 | [Enable HSM customer-managed keys for managed services](<cmk_hsm_managed_services_azure.md>) | how-to | 1 |
| 82 | [Customer-managed keys for DBFS root](<customer_managed_keys_dbfs.md>) | landing-page | 1 |
| 83 | [Configure customer-managed keys for DBFS using the Azure portal](<cmk_dbfs_azure_portal.md>) | how-to | 1 |
| 84 | [Configure customer-managed keys for DBFS using the Azure CLI](<cmk_dbfs_azure_cli.md>) | how-to | 1 |
| 85 | [Configure customer-managed keys for DBFS using PowerShell](<cmk_dbfs_powershell.md>) | how-to | 1 |
| 86 | [Configure HSM customer-managed keys for DBFS using the Azure portal](<cmk_hsm_dbfs_azure_portal.md>) | how-to | 1 |
| 87 | [Configure HSM customer-managed keys for DBFS using the Azure CLI](<cmk_hsm_dbfs_azure_cli.md>) | how-to | 1 |
| 88 | [Configure HSM customer-managed keys for DBFS using PowerShell](<cmk_hsm_dbfs_powershell.md>) | how-to | 1 |
| 89 | [Customer-managed keys for Unity Catalog](<cmek_unity_catalog.md>) | how-to | 1 |
| 90 | [Encrypt traffic between cluster worker nodes](<encrypt_otw.md>) | how-to | 1 |
| 91 | [Configure double encryption for DBFS root](<double_encryption.md>) | how-to | 1 |
| 92 | [Encrypt queries, query history, and query results](<sql_encryption.md>) | how-to | 1 |
| 93 | [Configure encryption for S3 with KMS](<kms_s3.md>) | how-to | 1 |
| 94 | [Secret management](<secrets/_index.md>) | how-to | 5 |
| 95 | [Secrets in Unity Catalog](<unity_catalog_secrets/_index.md>) | how-to | 8 |
| 96 | [Configure external secrets in Unity Catalog](<configure_external_secrets.md>) | how-to | 1 |
| 97 | [Use a secret in a Spark configuration property or environment variable](<secrets_spark_conf_env_var.md>) | how-to | 1 |
| 98 | [Configure enhanced security and compliance settings](<enhanced_security_compliance/_index.md>) | how-to | 3 |
| 99 | [Export workspace data](<export_workspace_data/_index.md>) | how-to | 6 |
| 100 | [Default workspace permissions](<default_permissions.md>) | reference | 1 |
| 101 | [Access control lists](<access_control/_index.md>) | reference | 9 |
| 102 | [Role-based access control (RBAC) limitations](<limitations.md>) | reference | 1 |
| 103 | [ARM template for firewall support for the workspace storage account](<firewall_support_arm_template.md>) | reference | 1 |
