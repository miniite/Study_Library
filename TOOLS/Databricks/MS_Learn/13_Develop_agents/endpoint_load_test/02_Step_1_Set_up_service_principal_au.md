---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/endpoint_load_test/02_Step_1_Set_up_service_principal_au"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a load test for AI Search endpoints - Step 1: Set up service principal authentication

[← Requirements](<01_Requirements.md>) · [Step 2: Configure your load test →](<03_Step_2_Configure_your_load_test.md>) · section 2/11 of [Configure a load test for AI Search endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/11)** - Load test a Databricks AI Search endpoint to measure latency, throughput, and error rates, find its maximum sustainable QPS, and size it for production.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test](https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

For production-like performance testing, always use OAuth service principal authentication. Service principals provide up to 100ms faster response time and higher request rate limits compared to Personal Access Tokens (PATs).

### Create and configure service principal

1. Create a Databricks service principal. For instructions, see  [Add service principals to your account](<../../25_Administration/manage_service_principals/_index.md>).
2. Grant permissions:

   - Navigate to your AI Search endpoint page.
   - Click **Permissions**.
   - Give the service principal **Can Query** permissions.
3. Create OAuth secret.

   - Go to the service principal details page.
   - Click the **Secrets** tab.
   - Click **Generate secret**.
   - Set lifetime (recommend 365 days for long-term testing).
   - **Copy both the Client ID and Secret immediately**.
4. Store credentials securely.

   - Create a Databricks secret scope. For instructions, see [Tutorial: Create and use a Databricks secret](<../../26_Security_compliance/example_secret_workflow.md>).
   - As shown in the following code example, store the service principal Client ID as `service_principal_client_id` and store the OAuth secret as `service_principal_client_secret`.

   ```python
   # In a Databricks notebook
   dbutils.secrets.put("load-test-auth", "service_principal_client_id", "<CLIENT_ID>")
   dbutils.secrets.put("load-test-auth", "service_principal_client_secret", "<SECRET>")
   ```
