---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/create_service_policy/05_Create_a_SQL_policy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/create-service-policy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and attach a service policy - Create a SQL policy

[← Create an LLM-as-a-judge policy](<04_Create_an_LLM_as_a_judge_policy.md>) · [Attach an external service policy →](<06_Attach_an_external_service_policy.md>) · section 5/8 of [Create and attach a service policy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Learn how to create a service policy function and attach it to an AI service registered in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/create-service-policy](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/create-service-policy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A custom SQL policy is a SQL function that returns a decision. Use it when the rule must be deterministic, when it depends on a tool's name or arguments or on who is calling, or when it must hold a call for human approval (`ASK`).

### Step 1: Write the policy function

A service policy function is a SQL UDF registered in Unity Catalog. It takes a single `VARIANT` parameter, `event` (the interaction data and context), and returns a `VARIANT` result:

```sql
CREATE OR REPLACE FUNCTION <catalog>.<schema>.<function_name>(
  event VARIANT
)
RETURNS VARIANT
LANGUAGE SQL
RETURN <expression>;
```

The function runs at both evaluation points; branch on `event:type::string` (`'request'` for the input phase, `'response'` for the output phase) to act on a single phase. For the full `event` fields, the return value, and the supported SQL subset, see [Service policy function reference](<../policy_function_reference.md>).

The function returns a decision: a `VARIANT` with a `result` field of `ALLOW`, `DENY`, or `ASK` and an optional `reason`. Build the result with `named_struct` and wrap it in `to_variant_object` so the function returns a `VARIANT`, keeping `result` and `reason` as top-level fields.

The `result` value determines what happens (it is case-insensitive):

- `ALLOW`: the interaction proceeds.
- `DENY`: Azure Databricks blocks the interaction. Instead of an error, the caller receives a successful (HTTP 200) response whose assistant turn reports the block, with the `reason` in a top-level `databricks_service_policy` object.
- `ASK`: on an MCP Service, the request pauses for user approval before the tool runs. If a custom SQL or Python policy returns `ASK` for a Model Service or Model Provider Service, Azure Databricks blocks the request or response because these services cannot ask the user for approval.

**Example: deny a GitHub push when an agent acts on a user's behalf**

To remove a tool for every caller, use [tool selection](<../../12_Unity_Gateway/govern_mcp_service/_index.md>) instead of a service policy. A service policy is useful when the decision depends on who is calling. This policy lets people call the `push_files` tool directly, but denies it when an agent or app calls it on a user's behalf (on-behalf-of, or OBO), as reported by `event:context.actor.context.is_on_behalf_of`:

```sql
CREATE OR REPLACE FUNCTION main.governance.block_agent_github_push(
  event VARIANT
)
RETURNS VARIANT
LANGUAGE SQL
RETURN
  CASE
    WHEN event:type::string = 'request'
      AND event:context.tool.name::string = 'push_files'
      AND event:context.actor.context.is_on_behalf_of::boolean = true
    THEN to_variant_object(named_struct('result', 'DENY', 'reason', 'Agents cannot push to GitHub on behalf of a user. Push the change yourself.'))
    ELSE to_variant_object(named_struct('result', 'ALLOW', 'reason', ''))
  END;
```

To allow specific agents instead of blocking all of them, check the agent's OAuth client ID. See [Restrict a sensitive tool to approved agents](<../policy_examples/01_Deterministic_SQL_policy_examples.md#restrict-a-sensitive-tool-to-approved-agents>). For the full list of actor fields, see [Service policy function reference](<../policy_function_reference.md>).

**Example: require human approval before a destructive tool runs**

This policy pauses any call to the `delete_repository` tool for human approval and allows all other interactions.

```sql
CREATE OR REPLACE FUNCTION main.governance.ask_before_repo_delete(
  event VARIANT
)
RETURNS VARIANT
LANGUAGE SQL
RETURN
  CASE
    WHEN event:context.tool.name::string = 'delete_repository'
    THEN to_variant_object(named_struct('result', 'ASK', 'reason', 'Deleting a repository requires human approval.'))
    ELSE to_variant_object(named_struct('result', 'ALLOW', 'reason', ''))
  END;
```

When this policy returns ASK, Azure Databricks pauses the call for human approval before it runs.

For external agents calling MCP Services, Azure Databricks delivers the approval decision using [MCP URL-mode elicitation](https://modelcontextprotocol.io/specification/2025-11-25/client/elicitation#url-mode-with-elicitation-required-error-flow): the user opens the provided URL to approve or decline the call. The external agent must retry the call after approval. To use ASK with an external agent, the agent's MCP client must support MCP protocol version `2025-11-25` or later.

For MCP Services, approving a tool call caches the approval for one hour, so an identical call isn't prompted again within that window.

`ASK` approval is available only for MCP Services during the input phase. If a custom SQL or Python policy returns `ASK` for a Model Service or Model Provider Service, Azure Databricks blocks the request or response because these services cannot ask the user for approval.

For more custom policies, including tool allowlists, keyword and topic blocks, prompt-length limits, and response checks, see [Service policy examples](<../policy_examples/_index.md>).

### Step 2: Attach the function to a service

1. In the workspace sidebar, click **AI Gateway**.
2. Select the service to govern: a model service on the **Models** tab, a model provider service on the **Providers** tab, or an MCP service on the **MCPs** tab.
3. Open the **Policies** tab, then click **New policy**.
4. Enter a **Name** for the policy.
5. In **Guardrail type**, select **Custom**.
6. Set the **Rank** to control evaluation order. The lowest rank runs first on the request and last on the response.
7. Under **Implementation**, select **Custom function**, then click **Select function** and select the SQL function you wrote in Step 1.
8. Click **Create policy**.

A custom SQL function has no **Phase** setting: it runs at both phases, so branch on `event:type` in the function body to scope its behavior (see [Step 1](#step-1-write-the-policy-function)). The policy appears on the service's **Policies** tab. Allow a short time for it to propagate before you test.
