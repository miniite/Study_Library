---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/moderate_tutorial/03_Step_2_Add_a_custom_request_policy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/moderate-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Add service policy guardrails to a model service - Step 2: Add a custom request policy

[← Step 1: Apply a built-in guardrail](<02_Step_1_Apply_a_built_in_guardrail.md>) · [Step 3: Add a custom response policy →](<04_Step_3_Add_a_custom_response_polic.md>) · section 3/5 of [Tutorial: Add service policy guardrails to a model service](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Tutorial: add built-in and custom service policy guardrails to a Model Service in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/moderate-tutorial](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/moderate-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Guardrails cover common risks. For a rule specific to your organization, write a custom policy, either a SQL function or an [LLM-as-a-judge policy](<../../27_Unity_Catalog/create_service_policy/04_Create_an_LLM_as_a_judge_policy.md#create-an-llm-as-a-judge-policy>). This tutorial uses SQL. A custom SQL policy is a UDF that takes `(event VARIANT)` and returns a decision. Read the message text from `event:context.message`, an API-agnostic projection of the last user or assistant message.

This policy denies any request that mentions a confidential project codename. The `event:type::string = 'request'` check confines it to the input phase (ON CALL):

```sql
CREATE OR REPLACE FUNCTION main.governance.block_confidential_codename(
  event VARIANT
)
RETURNS VARIANT
LANGUAGE SQL
RETURN
  CASE
    WHEN event:type::string = 'request'
      AND contains(lower(event:context.message::string), 'project aurora')
    THEN to_variant_object(named_struct('result', 'DENY', 'reason', 'Requests about confidential projects are not permitted.'))
    ELSE to_variant_object(named_struct('result', 'ALLOW', 'reason', ''))
  END;
```

`contains` and `lower` are part of the SQL subset supported in policy bodies. For the full list and the rules for writing a policy function, see [Service policy function reference](<../../27_Unity_Catalog/policy_function_reference.md>).

Attach the function as a custom policy, scoped to the request phase:

1. On the model service's **Policies** tab, click **New policy** and enter a **Name**, such as `block-codename`.
2. In **Guardrail type**, select **Custom**.
3. Click **Custom function**, then **Select function**, and select `main.governance.block_confidential_codename`.
4. Under **Phase**, select only **Input guardrails (Before the Model)**, because this is a request policy.
5. Set **Rank** to `10`, then click **Create policy**.
