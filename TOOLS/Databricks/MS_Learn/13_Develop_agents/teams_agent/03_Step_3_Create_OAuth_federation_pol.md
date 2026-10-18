---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/teams_agent/03_Step_3_Create_OAuth_federation_pol"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/teams-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect an agent to Microsoft Teams - Step 3. Create OAuth federation policy in Databricks

[← Step 2. Configure Azure resources](<02_Step_2_Configure_Azure_resources.md>) · [Step 4. Deploy bot code to Azure Web App →](<04_Step_4_Deploy_bot_code_to_Azure_We.md>) · section 3/4 of [Connect an agent to Microsoft Teams](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Create an agent that interacts with Microsoft Teams using OAuth On Behalf Of authentication through Azure Bot Service.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/teams-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/teams-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create an OAuth federation policy to enable secure "on behalf of the user" authentication between Microsoft Teams and Databricks. This policy allows token exchange between Microsoft Entra ID and Databricks REST APIs.

For detailed information about federation policies, see:

- [Configure a federation policy](<../../23_Developers/oauth_federation_policy/_index.md>)
- [Authenticate with an identity provider token](<../../23_Developers/oauth_federation_exchange/_index.md>)

Note

You must be a Databricks admint to create federation policies.

### Create the federation policy using Databricks CLI

1. Log in to the Databricks account console using your Databricks account ID:

   ```bash
   databricks auth login --host https://accounts.azuredatabricks.net/ --account-id <your_databricks_account_id>
   ```
2. Create the federation policy using your Azure application's `app_id` and `tenant_id`:

   ```bash
   databricks account federation-policy create --json '{
     "oidc_policy": {
       "issuer": "https://login.microsoftonline.com/<tenant_id>/v2.0",
       "audiences": [
         "<app_id>"
       ],
       "subject_claim": "preferred_username"
     }
   }'
   ```

After you create the federation policy, you can exchange Microsoft Entra ID tokens for Databricks tokens, which allows authenticated requests to Databricks APIs on behalf of the user.
