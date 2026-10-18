---
id: "Certifications/Azure_Certification/AZ_900/MS_Learn/02_Describe_Azure_Architecture_and_Services/05_Describe_Azure_identity_access_and_security/11_Module_assessment"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/AZ_900/MS_Learn/02_Describe_Azure_Architecture_and_Services/05_Describe_Azure_identity_access_and_security"
tools: ["Azure"]
source: "Microsoft Learn (MicrosoftDocs/learn), text CC BY 4.0, images (c) Microsoft - local personal study copy."
---

# Module assessment

**L4 Advanced** · [↑ Describe Azure identity, access, and security](<_index.md>) · Part of AZ-900 · Source: Microsoft Learn module `describe-azure-identity-access-security`

Choose the best response for each question.

## Check your knowledge

**1. Which Microsoft Entra tool can vary the credentials needed to log in based on signals, such as where the user is located?**

- [x] Conditional Access
- [ ] Guest access
- [ ] Passwordless

> **Answer:** Conditional Access - Conditional Access is a tool that Microsoft Entra ID uses to allow (or deny) access to resources based on identity signals. Conditional Access might challenge you for a second authentication factor if your sign-in signals are unusual or from an unexpected location.

**2. Which security model assumes the worst-case security scenario, and protects resources accordingly?**

- [x] Zero Trust
- [ ] Defense-in-depth
- [ ] Role-based access control

> **Answer:** Zero Trust - Zero Trust is a security model that assumes the worst case scenario and protects resources with that expectation.

**3. A user is simultaneously assigned multiple roles that use role-based access control. What are their actual permissions? The role permissions are: Role 1 - read || Role 2 - write || Role 3 - read and write.**

- [ ] Read only
- [ ] Write only
- [x] Read and write

> **Answer:** Read and write - Role-based access control, using an allow model, grants all of the permissions assigned in all of the assigned roles.

**4. Which Azure service is designed to securely store secrets, certificates, and encryption keys for your applications?**

- [x] Azure Key Vault
- [ ] Azure Policy
- [ ] Azure Monitor

> **Answer:** Azure Key Vault - Azure Key Vault is used to securely store and manage secrets, certificates, and keys.
