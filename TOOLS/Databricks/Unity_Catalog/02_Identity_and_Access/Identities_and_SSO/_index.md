---
id: "TOOLS/Databricks/Unity_Catalog/02_Identity_and_Access/Identities_and_SSO"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Identities, Groups, SCIM and SSO

**L4 Advanced** · [↑ Identity and Access Control](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Unity Catalog identities live at the account level — users, groups and service principals — usually provisioned from your identity provider with SCIM and signed in through SSO, so access policy is written against groups.

### 1. The big picture
Permissions are only as manageable as the identities behind them. Databricks separates *authentication* (proving who you are, via SSO/OAuth/tokens) from *authorization* (UC privileges). Identities are managed once at the account and assigned to workspaces, avoiding per-workspace user lists.

### 2. Core concepts and vocabulary
- **Account-level identity** — user/group/service principal defined in the account console.
- **User** — a person, identified by email.
- **Group** — collection of users, service principals or other groups (nesting supported).
- **Service principal** — non-human identity for automation, with OAuth credentials.
- **SSO** — single sign-on via SAML 2.0 or OIDC with an IdP (Entra ID, Okta, etc.).
- **SCIM provisioning** — automatic sync of users/groups from the IdP.
- **Identity federation** — account identities assigned to workspaces.
- **Workspace admin / account admin / metastore admin** — administrative roles.
- **PAT vs OAuth** — personal access token vs short-lived OAuth tokens (preferred).
- **Entitlements** — workspace capabilities (e.g. cluster creation, SQL access).

### 3. How it works, step by step
1. Configure SSO between the IdP and the account.
2. Enable SCIM so the IdP pushes users and groups.
3. Assign groups to workspaces and set entitlements.
4. Create service principals for jobs and CI/CD; grant them only needed privileges.
5. Users sign in via SSO; the session carries their identity into every query.
6. UC evaluates privileges using the user's identity and group memberships.
7. Offboarding: deactivate in the IdP → SCIM removes access everywhere.

### 4. Worked example
```sql
-- Grants reference account-level groups
GRANT USE CATALOG ON CATALOG prod TO `data-engineers`;
GRANT USE SCHEMA, SELECT, MODIFY ON SCHEMA prod.sales TO `sales-pipeline-sp`;   -- service principal

SELECT current_user(), is_account_group_member('data-engineers');
```
Reading it: jobs run as a service principal (not a person), so they keep working when staff leave and audit logs show the automation identity. The membership function can be used in dynamic views.

### 5. Under the hood
Group membership is resolved at query time from the account, so adding a user to a group in the IdP takes effect after the next SCIM sync, without grant changes. Service principals authenticate with OAuth machine-to-machine (client ID + secret) or cloud-native federation, getting short-lived tokens. Legacy workspace-local groups are not visible to UC, which is why migrating them to account groups is a prerequisite for UC.

### 6. Performance and design implications
- Model groups by role and domain (`finance-analysts`, `prod-etl`) and nest them for hierarchies.
- Run production jobs as service principals; avoid personal tokens in automation.
- Prefer OAuth/short-lived tokens; set PAT expiry limits.
- Keep the IdP the source of truth to ensure fast offboarding.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| Account console SSO config | SAML/OIDC login | enterprise setup |
| SCIM provisioning | sync users/groups | always with an IdP |
| Service principals | automation identity | jobs, CI/CD |
| `current_user()`, `is_account_group_member()` | identity functions | dynamic views |
| Token policies | restrict PATs | security hardening |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| IdP-driven groups | Small team manually managing (still fine, but error-prone) |
| Service principals for jobs | Quick personal experiments |
| OAuth M2M | Legacy tools that only accept PATs |

### 9. Common mistakes
- Jobs running as individuals → break at offboarding → service principals.
- Workspace-local groups → invisible to UC → migrate to account groups.
- Long-lived PATs shared in scripts → leak risk → OAuth, expiry.
- Granting to users → unmanageable → groups.
- Over-broad admin roles → blast radius → least privilege admins.

### 10. 🎯 Interview kit
**30-second answer:** Identities are account-level: users, groups, service principals, provisioned via SCIM from the IdP and authenticated with SSO. UC grants target groups, jobs run as service principals, and offboarding flows from the IdP.

**Structure a longer answer:** authN vs authZ → provisioning → group design → automation identities → offboarding.

**Likely follow-ups:** *Why service principals?* *Account vs workspace groups?* *PAT vs OAuth?*

**Signals interviewers look for:** automation and lifecycle thinking.

### 11. Check yourself
- [ ] Explain the SSO + SCIM flow.
- [ ] Design groups for three teams.
- [ ] Move a job to a service principal.
- [ ] State why local groups don't work with UC.
<!-- explainer:end -->

## References

- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Implementing Data Governance › Identity Management
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Unity Catalog Under the Hood › Definition: System for Cross-Domain Identity Management
- *Databricks Certified Data Engineer Associate Study Guide* — Derar Alhussein — Implementing Data Governance › Service principals
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Identity Management › Single Sign-On
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Identity Management › Programmatic Authentication Methods
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Identity Management › Cloud-Specific SSO Options
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — I

