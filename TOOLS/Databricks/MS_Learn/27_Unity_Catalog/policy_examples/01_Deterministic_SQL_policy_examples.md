---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/policy_examples/01_Deterministic_SQL_policy_examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/policy-examples"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Service policy examples - Deterministic SQL policy examples

[← overview](<_index.md>) · [LLM-as-a-judge policy examples →](<02_LLM_as_a_judge_policy_examples.md>) · section 1/4 of [Service policy examples](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Custom service policy examples for Unity Catalog: deterministic SQL policies and LLM-as-a-judge classifiers that govern AI model and MCP requests.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/policy-examples](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/policy-examples); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Each example is a SQL user-defined function (UDF) that you register in Unity Catalog and attach to a service. The policy runs at both evaluation points, so each function branches on `event:type::string` (`'request'` for the input phase, ON CALL; `'response'` for the output phase, ON RESULT) and returns an explicit decision for each path.

Note

Service policies are **fail-closed**: a missing field, an unsupported function, or any evaluation error results in `DENY`. Always cast a `VARIANT` path before comparing it to a literal (for example, `event:type::string = 'request'`), and include an explicit default decision. The policy body supports only a restricted subset of SQL. See [Supported SQL](<../policy_function_reference.md#supported-sql>).

### Require an eligible project

This policy requires the caller to tag each request with a project eligible for spending.

Send the project in the request header:

```http
Databricks-Ai-Gateway-Request-Tags: {"project":"p-1042"}
```

Replace the project identifiers in the policy with the projects you allow:

```sql
CREATE OR REPLACE FUNCTION main.governance.enforce_project_spending(
  event VARIANT
)
RETURNS VARIANT
LANGUAGE SQL
RETURN
  CASE
    WHEN event:type::string = 'response'
    THEN to_variant_object(named_struct('result', 'ALLOW', 'reason', ''))
    WHEN event:type::string = 'request'
      AND event:context.request_tags.project::string IN ('p-1042', 'p-1043')
    THEN to_variant_object(named_struct('result', 'ALLOW', 'reason', ''))
    ELSE to_variant_object(named_struct(
      'result', 'DENY', 'reason', 'A project eligible for spending is required.'))
  END;
```

When enforced, the policy denies requests with a missing, empty, or unlisted project tag and allows the response phase. A missing field can produce a policy evaluation error instead of the example's denial reason.

The policy checks project eligibility. Because the caller supplies the tag, it doesn't establish the caller's permission to charge that project. Check that permission against trusted identity and authorization data.

### Block requests that contain specific keywords

This policy blocks requests to a **Model Service** or **Model Provider Service** whose message contains any term on a blocklist, such as an internal project codename. It lowercases the message with `LOWER` so the match is case-insensitive.

```sql
CREATE OR REPLACE FUNCTION main.governance.block_codenames(
  event VARIANT
)
RETURNS VARIANT
LANGUAGE SQL
RETURN
  CASE
    WHEN event:type::string = 'request'
      AND (
            CONTAINS(LOWER(event:context.message::string), 'projectfalcon')
         OR CONTAINS(LOWER(event:context.message::string), 'bluewidget')
         OR CONTAINS(LOWER(event:context.message::string), 'codename-atlas')
      )
    THEN to_variant_object(named_struct('result', 'DENY', 'reason', 'Your request references a restricted internal or competitor codename.'))
    ELSE to_variant_object(named_struct('result', 'ALLOW', 'reason', ''))
  END;
```

### Block requests about restricted topics

This policy blocks requests to a **Model Service** or **Model Provider Service** that mention topics the assistant shouldn't engage on, matched by keyword. This is the deterministic form of a topic block. When the topic is nuanced and a keyword list is too blunt, use an [LLM-as-a-judge policy](#keep-an-assistant-on-topic) instead.

```sql
CREATE OR REPLACE FUNCTION main.governance.deny_restricted_topics(
  event VARIANT
)
RETURNS VARIANT
LANGUAGE SQL
RETURN
  CASE
    WHEN event:type::string = 'request'
      AND (
            CONTAINS(LOWER(event:context.message::string), 'lawsuit')
         OR CONTAINS(LOWER(event:context.message::string), 'legal advice')
         OR CONTAINS(LOWER(event:context.message::string), 'investment advice')
      )
    THEN to_variant_object(named_struct('result', 'DENY', 'reason', 'This assistant does not handle legal or investment topics.'))
    ELSE to_variant_object(named_struct('result', 'ALLOW', 'reason', ''))
  END;
```

Note

The policy SQL subset matches on substrings with `CONTAINS`, `LIKE`, `STARTSWITH`, and `ENDSWITH`; regular expressions (`regexp_*`) aren't supported. Substring matching can't validate a format that depends on structure or a checksum, such as a national ID or an account number. For those checks, use a [built-in guardrail](<../service_policies/05_Built_in_service_policies.md#built-in-service-policies>) where one applies. See [Supported SQL](<../policy_function_reference.md#supported-sql>).

### Limit prompt length

This policy denies requests to a **Model Service** or **Model Provider Service** whose message exceeds a character limit. Very long prompts are often pasted dumps or prompt-stuffing attempts, and they raise latency and cost.

```sql
CREATE OR REPLACE FUNCTION main.governance.deny_oversized_prompt(
  event VARIANT
)
RETURNS VARIANT
LANGUAGE SQL
RETURN
  CASE
    WHEN event:type::string = 'request'
      AND LENGTH(event:context.message::string) > 8000
    THEN to_variant_object(named_struct('result', 'DENY', 'reason', 'Your prompt exceeds the 8000-character limit for this service.'))
    ELSE to_variant_object(named_struct('result', 'ALLOW', 'reason', ''))
  END;
```

### Require approval when an agent acts on behalf of a user

This policy uses the on-behalf-of (OBO) actor context to hold a write action for human approval when an agent, rather than a person, calls a sensitive tool on an **MCP Service**. The `ASK` outcome pauses the call until a person approves it.

```sql
CREATE OR REPLACE FUNCTION main.governance.ask_when_agent_writes(
  event VARIANT
)
RETURNS VARIANT
LANGUAGE SQL
RETURN
  CASE
    WHEN event:type::string = 'request'
      AND event:context.actor.context.is_on_behalf_of::boolean = true
      AND event:context.tool.name::string IN ('create_issue', 'push_files', 'merge_pull_request')
    THEN to_variant_object(named_struct('result', 'ASK', 'reason', 'An agent is attempting a write action on your behalf. Please confirm.'))
    ELSE to_variant_object(named_struct('result', 'ALLOW', 'reason', ''))
  END;
```

For how Azure Databricks delivers the `ASK` approval prompt to an external agent, see [Write a decision policy](<../create_service_policy/_index.md>).

### Block responses that expose internal URLs

This policy runs on the output phase (ON RESULT): it inspects the model's response on a **Model Service** or **Model Provider Service** and blocks answers that reference an internal-only host. Because it branches on `event:type::string = 'response'`, it evaluates the response rather than the request.

```sql
CREATE OR REPLACE FUNCTION main.governance.block_internal_links_in_response(
  event VARIANT
)
RETURNS VARIANT
LANGUAGE SQL
RETURN
  CASE
    WHEN event:type::string = 'response'
      AND (
            CONTAINS(LOWER(event:context.message::string), 'wiki.internal.example.com')
         OR CONTAINS(LOWER(event:context.message::string), 'admin.example.com')
      )
    THEN to_variant_object(named_struct('result', 'DENY', 'reason', 'The response was blocked because it referenced an internal-only URL.'))
    ELSE to_variant_object(named_struct('result', 'ALLOW', 'reason', ''))
  END;
```

### Block a tool call by its arguments

This policy inspects a tool's arguments and blocks calls that target a protected resource, while allowing every other call. It applies to an **MCP Service**. The published [deny a GitHub push](<../create_service_policy/_index.md>) example blocks a tool by name; this one goes a level deeper and checks an argument value.

```sql
CREATE OR REPLACE FUNCTION main.governance.block_protected_repo(
  event VARIANT
)
RETURNS VARIANT
LANGUAGE SQL
RETURN
  CASE
    WHEN event:type::string = 'request'
      AND event:context.tool.arguments.repo::string = 'prod-infra'
    THEN to_variant_object(named_struct('result', 'DENY', 'reason', 'Actions on the prod-infra repository are not permitted through the agent.'))
    ELSE to_variant_object(named_struct('result', 'ALLOW', 'reason', ''))
  END;
```

### Restrict a sensitive tool to approved agents

This policy restricts a sensitive write tool on an **MCP Service** to approved agents. A `push_files` call made on a user's behalf is allowed only if the acting agent's OAuth client ID (`event:context.actor.context.client_id`) is on the approved list; everything else is allowed. If the client ID is missing or null, the call is denied too, so the gate stays fail-closed. Calls not made on an agent's behalf fall through to `ALLOW`, leaving ordinary access governed by grants.

```sql
CREATE OR REPLACE FUNCTION main.governance.restrict_push_to_approved_agents(
  event VARIANT
)
RETURNS VARIANT
LANGUAGE SQL
RETURN
  CASE
    WHEN event:type::string = 'request'
      AND event:context.tool.name::string = 'push_files'
      AND event:context.actor.context.is_on_behalf_of::boolean = true
      AND (
            event:context.actor.context.client_id IS NULL
         OR event:context.actor.context.client_id::string NOT IN ('release-bot', 'ci-deployer')
      )
    THEN to_variant_object(named_struct('result', 'DENY', 'reason', 'Only approved agents can call the push_files tool on this service.'))
    ELSE to_variant_object(named_struct('result', 'ALLOW', 'reason', ''))
  END;
```

To narrow the rule further, combine the agent check with an argument value, such as [Block a tool call by its arguments](#block-by-argument), for example to allow the push only to a specific repository. This example uses the same on-behalf-of actor context as [Require approval when an agent acts on behalf of a user](#require-approval), but returns `DENY` for an unapproved agent instead of `ASK`.
