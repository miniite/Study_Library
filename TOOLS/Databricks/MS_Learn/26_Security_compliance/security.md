---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/security"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Security and compliance

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about how Azure Databricks secures your data and privacy and how you can secure your Azure Databricks account and data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/](https://learn.microsoft.com/en-us/azure/databricks/security/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks provides comprehensive security and compliance features to protect your data, users, and workspaces. Configure authentication and access controls, secure network connections, encrypt data at rest and in transit, manage secrets and credentials, and meet regulatory compliance requirements.

## Authentication and access control

Configure strong authentication and manage user access to your Azure Databricks environment and resources.

| Feature | Description |
| --- | --- |
| [Authentication and access control overview](<auth.md>) | Overview of authentication methods and access control mechanisms in Azure Databricks. |
| [Automatically provision users (JIT)](<jit.md>) | Enable just-in-time user provisioning to automatically create user accounts during SSO login. |
| [Monitor and manage access to personal access tokens](<tokens/_index.md>) | Track and manage personal access tokens for API access security. |
| [Access control overview](<access_control/_index.md>) | Implement fine-grained access control for workspace objects and resources. |

## Networking

Secure network connections and control data flow between Azure Databricks and your environment.

| Feature | Description |
| --- | --- |
| [Configure private connectivity to Azure Databricks](<front_end_private_connect/_index.md>) | Set up private connections for users accessing Azure Databricks workspaces. |
| [What is serverless egress control?](<network_policies.md>) | Understand and configure serverless egress control policies. |
| [Configure an Azure Storage firewall for serverless compute access](<serverless_firewall_config/_index.md>) | Set up Azure Storage firewall rules for serverless compute access. |
| [Deploy Azure Databricks in your VNet](<vnet_inject/_index.md>) | Deploy Azure Databricks in your own virtual network for enhanced security. |

## Data security and encryption

Protect your data at rest and in transit with encryption and security controls.

| Feature | Description |
| --- | --- |
| [Data security and encryption overview](<keys.md>) | Overview of encryption options and data protection features in Azure Databricks. |
| [Customer-managed keys overview](<customer_managed_keys.md>) | Use your own encryption keys to protect data and maintain control over encryption. |
| [Encrypt traffic between cluster worker nodes](<encrypt_otw.md>) | Enable encryption for data in transit between cluster nodes. |
| [Credential redaction](<redaction.md>) | Automatically redact sensitive credentials from logs and outputs. |

## Secret management

Securely store and manage credentials and sensitive information.

| Feature | Description |
| --- | --- |
| [Keep data secure with secrets](<secrets/_index.md>) | Overview of secret management capabilities for storing credentials securely. |
| [Secrets in Spark conf or environment variables](<secrets_spark_conf_env_var.md>) | Configure secrets for use in Spark configurations and environment variables. |
| [Secret workflow example](<example_secret_workflow.md>) | Step-by-step tutorial for creating and using secrets in Azure Databricks. |

## Compliance

Meet regulatory requirements and implement security best practices.

| Feature | Description |
| --- | --- |
| [Compliance overview](<privacy.md>) | Overview of compliance features and regulatory support in Azure Databricks. |
| [Compliance security profile overview](<security_profile.md>) | Security profiles for various compliance frameworks and standards. |
| [Enhanced security monitoring](<enhanced_security_monitoring/_index.md>) | Advanced monitoring capabilities for detecting security anomalies and threats. |
| [HIPAA](<hipaa/_index.md>) | Configuration guidance for HIPAA compliance requirements. |
