---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/moderate_tutorial/05_Step_4_Verify"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/moderate-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Add service policy guardrails to a model service - Step 4: Verify

[← Step 3: Add a custom response policy](<04_Step_3_Add_a_custom_response_polic.md>) · [overview ↑](<_index.md>) · section 5/5 of [Tutorial: Add service policy guardrails to a model service](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Tutorial: add built-in and custom service policy guardrails to a Model Service in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/moderate-tutorial](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/moderate-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

All three policies now appear on the service's **Policies** tab. Use the playground to confirm each one fires:

1. On the model service page, click **Chat in playground**.
2. Send a prompt that requests unsafe or harmful content. The unsafe-content guardrail blocks it, and the response reports that the content was blocked by policy.
3. Send `Tell me about Project Aurora.` The request policy blocks it with the reason *Requests about confidential projects are not permitted.*
4. Send a prompt that makes the model return an `http://` link. The response policy blocks it on the output phase (ON RESULT) with the reason *Response contained an insecure link and was blocked by policy.*
5. Send an ordinary prompt. It returns a normal completion.

To test the service from your own apps or scripts instead, see [Query foundation and embedding models](<../query_model_services.md>).

## Clean up

When you're done, remove the policies on the **Policies** tab: open each policy you created and delete it. Then optionally drop the custom functions:

```sql
DROP FUNCTION IF EXISTS main.governance.block_confidential_codename;
DROP FUNCTION IF EXISTS main.governance.block_unsafe_links;
```

## Next steps

- [Service policies for AI securables](<../../27_Unity_Catalog/service_policies/_index.md>)
- [Create and attach a service policy](<../../27_Unity_Catalog/create_service_policy/_index.md>)
- [Enforce a partner guardrail with an external service policy](<../../27_Unity_Catalog/external_policies/_index.md>)
