---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/govern_mcp_service/02_Apply_policies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-mcp-service"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Govern an MCP - Apply policies

[← Share an MCP](<01_Share_an_MCP.md>) · [Monitor usage →](<03_Monitor_usage.md>) · section 2/4 of [Govern an MCP](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Govern an MCP in Unity Catalog with tool selection, policies, network access, privileges, rate limits, and monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-mcp-service](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-mcp-service); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

MCP policies require the **Unity Gateway** beta. An account admin enables it from the account console **Previews** page. See [Manage account previews](<../../25_Administration/manage_previews.md#account>).

A policy evaluates a tool call before it runs (`ON CALL`) and can evaluate its result (`ON RESULT`). It can allow, block, or require approval for a call without changing the tool list. You need `MANAGE` on the MCP to attach a policy. See [Create and attach a policy](<../../27_Unity_Catalog/create_service_policy/_index.md>) for the full setup requirements.

### Block sensitive data in tool calls and results

Use the built-in **Sensitive Data Detection** policy to block calls containing personally identifiable information (PII):

1. Open **Unity Gateway**, select **MCPs**, and open the MCP.
2. Open **Policies**, click **New policy**, and enter a name, such as `block_sensitive_data`.
3. Under **Guardrail type**, select **Sensitive Data Detection**.
4. Under **Classification tags**, select the categories to block, such as `class.us_ssn` and `class.credit_card`. Select **Block** as the action.
5. Under **Phase**, select both **Input** and **Output** to inspect tool arguments and tool results.
6. Set the **Rank**, then click **Create policy**.

The policy applies to all account users on the MCP during Beta. For category behavior and more options, see [Detect sensitive data with a policy](<../../27_Unity_Catalog/detect_sensitive_data/_index.md>).

### Restrict a tool for a specific agent

For a registered MCP that exposes `push_files`, this custom function denies that tool when the acting agent has a specific OAuth client ID. Replace `<agent-oauth-client-id>` with the agent's client ID and `main.governance` with a schema where you can create functions:

```sql
CREATE OR REPLACE FUNCTION main.governance.block_agent_push(event VARIANT)
RETURNS VARIANT
LANGUAGE SQL
RETURN
  CASE
    WHEN event:type::string = 'request'
      AND event:context.tool.name::string = 'push_files'
      AND event:context.actor.context.is_on_behalf_of::boolean = true
      AND event:context.actor.context.client_id::string = '<agent-oauth-client-id>'
    THEN to_variant_object(named_struct('result', 'DENY', 'reason', 'This agent cannot call push_files.'))
    ELSE to_variant_object(named_struct('result', 'ALLOW', 'reason', ''))
  END;
```

1. Run the SQL in a SQL editor to create the function.
2. Open the MCP's **Policies** tab and click **New policy**.
3. Enter a name, select **Custom** under **Guardrail type**, then select the function. Set the **Rank** and click **Create policy**.
4. Call `push_files` through that agent to verify the denial. A call through a different agent should remain allowed by this policy.

This example identifies the agent only for on-behalf-of calls that include its OAuth client ID. The tool still appears in `tools/list`. To remove it for every caller, use [tool selection](#select-tools). See [Policy function reference](<../../27_Unity_Catalog/policy_function_reference.md>) for the actor fields and [custom policy setup](<../../27_Unity_Catalog/create_service_policy/_index.md>) for function privileges. For a built-in GitHub write policy, follow [Govern a coding agent's GitHub MCP access](<../govern_coding_agent_tutorial.md>).

### Enforce a partner guardrail on tool calls

If you already use a third-party guardrail vendor that implements the Azure Databricks external policy API, attach an external service policy to the MCP. Azure Databricks sends the vendor the tool name and arguments on the input phase and the tool result on the output phase, and enforces the vendor's `ALLOW` or `DENY` verdict.

1. Open the MCP's **Policies** tab and click **New policy**.
2. Enter a name, and select **External** under **Guardrail type**.
3. Select an existing Unity Catalog HTTP connection to your vendor's endpoint, or create one with the vendor's OAuth machine-to-machine credentials.
4. Under **Phase**, select **Input**, **Output**, or both. Set the **Rank**, then click **Create policy**.

External service policies fail closed: if the vendor's endpoint is unreachable or slow, Azure Databricks denies the call. For connection fields, the content sent to the vendor, and network egress guidance, see [Enforce a partner guardrail with an external service policy](<../../27_Unity_Catalog/external_policies/_index.md>).

## Limit call volume

To cap an MCP at 60 tool calls per minute across all callers:

1. Open the MCP in **Unity Gateway**, under **MCPs**.
2. On **Overview**, find **Rate limits** and click **Set up** or **Edit**.
3. Enter `60` in the **Service** QPM field and click **Save**.

MCP rate limits apply to `tools/call` requests and use queries per minute (QPM). Calls over the limit return HTTP 429. See [Rate limits](<../rate_limits.md>) for per-user and group limits.
