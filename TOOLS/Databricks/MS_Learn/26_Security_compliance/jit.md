---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/jit"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/jit"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatically provision users (JIT)

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/auth/jit)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure just-in-time (JIT) provisioning in your Azure Databricks account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/jit](https://learn.microsoft.com/en-us/azure/databricks/security/auth/jit); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains how to automatically create user accounts when users first log in to Azure Databricks using just-in-time (JIT) provisioning.

## What is JIT provisioning?

JIT provisioning in Azure Databricks is a security and provisioning model that automatically creates new user accounts during first-time authentication. When a user logs in to Azure Databricks for the first time using single sign-on (SSO), Azure Databricks checks if the user already has an account. If not, Azure Databricks instantly provisions a new user account using details from the identity provider, such as the user's name and email address. This process, known as JIT provisioning, streamlines onboarding.

### JIT provisioning defaults

JIT provisioning defaults depend on when your account was created:

- **Default ON for accounts using automatic identity management**.
  JIT provisioning is always enabled and cannot be turned off when automatic identity management is enabled. See [Automatic identity management](<../25_Administration/automatic_identity_management/_index.md>).
- **Default ON for accounts created after May 1, 2025:**
  New users are automatically provisioned upon their first successful login.
- **Default OFF for accounts before May 1, 2025:**
  You must enable JIT provisioning if you want new users to be automatically provisioned upon first login.

## Enable JIT provisioning

1. As an account admin, log in to the account console and click the **Security** icon in the sidebar.
2. Click the **Identity provider setup** tab.
3. In the **Identity management** section, enable **Create new identities during first-time authentication**.
