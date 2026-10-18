---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/moderate_tutorial/04_Step_3_Add_a_custom_response_polic"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/moderate-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Add service policy guardrails to a model service - Step 3: Add a custom response policy

[← Step 2: Add a custom request policy](<03_Step_2_Add_a_custom_request_policy.md>) · [Step 4: Verify →](<05_Step_4_Verify.md>) · section 4/5 of [Tutorial: Add service policy guardrails to a model service](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Tutorial: add built-in and custom service policy guardrails to a Model Service in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/moderate-tutorial](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/moderate-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A model can also return content you don't want to pass through. This policy denies a response that contains an insecure link (an `http://` URL or a `javascript:` URI). The `event:type::string = 'response'` check confines it to the output phase (ON RESULT), so a user who merely mentions those schemes in a prompt doesn't trip it on the way in:

```sql
CREATE OR REPLACE FUNCTION main.governance.block_unsafe_links(
  event VARIANT
)
RETURNS VARIANT
LANGUAGE SQL
RETURN
  CASE
    WHEN event:type::string = 'response'
      AND (contains(lower(event:context.message::string), 'http://')
        OR contains(lower(event:context.message::string), 'javascript:'))
    THEN to_variant_object(named_struct('result', 'DENY', 'reason', 'Response contained an insecure link and was blocked by policy.'))
    ELSE to_variant_object(named_struct('result', 'ALLOW', 'reason', ''))
  END;
```

Attach the function as a custom policy, scoped to the response phase:

1. On the **Policies** tab, click **New policy** and enter a **Name**, such as `block-unsafe-links`.
2. In **Guardrail type**, select **Custom**, then select `main.governance.block_unsafe_links` under **Custom function**.
3. Under **Phase**, select only **Output guardrails (After the Model)**, because this is a response policy.
4. Set **Rank** to `20`, then click **Create policy**.
