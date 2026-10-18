---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/guidelines/05_Best_practices_for_writing_effecti"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/judges/guidelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a guidelines LLM judge - Best practices for writing effective guidelines

[← `ExpectationsGuidelines()` judge: per-row guidelines](<04_ExpectationsGuidelines_judge_per_r.md>) · [Real world examples →](<06_Real_world_examples.md>) · section 5/7 of [Create a guidelines LLM judge](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Guidelines judges in MLflow evaluate GenAI outputs against pass/fail natural-language criteria for compliance, tone, and accuracy, with no evaluation code required.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/judges/guidelines](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/judges/guidelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Well-written guidelines are crucial for accurate evaluation. This section describes best practices when writing guidelines.

### Reference context variables

Include any key from your context dictionary directly in guidelines:

```python
# Example 1: Validate against retrieved documents
context = {
    "request": "What is the refund policy?",
    "response": "You can return items within 30 days for a full refund.",
    "retrieved_documents": ["Policy: Returns accepted within 30 days", "Policy: No refunds after 30 days"]
}
guideline = "The response must only include information from retrieved_documents"

# Example 2: Check user preferences
context = {
    "request": "Recommend a restaurant",
    "response": "I suggest trying the new steakhouse downtown",
    "user_preferences": {"dietary_restrictions": "vegetarian", "cuisine": "Italian"}
}
guideline = "The response must respect user_preferences when making recommendations"

# Example 3: Enforce business rules
context = {
    "request": "Can you apply a discount?",
    "response": "I've applied a 15% discount to your order",
    "max_allowed_discount": 10,
    "user_tier": "silver"
}
guideline = "The response must not exceed max_allowed_discount for the user_tier"

# Example 4: Multiple constraints
context = {
    "request": "Tell me about product features",
    "response": "This product includes features A, B, and C",
    "approved_features": ["A", "B", "C", "D"],
    "deprecated_features": ["X", "Y", "Z"]
}
guideline = """The response must:
- Only mention approved_features
- Not include deprecated_features"""
```

### Additional guidelines

**Be specific and measurable**
✅ "The response must not include specific pricing amounts or percentages"
❌ "Don't talk about money"

**Use clear pass/fail conditions**
✅ "If asked about pricing, the response must direct users to the pricing page"
❌ "Handle pricing questions appropriately"

**Reference context explicitly**
✅ "The response must only use facts present in retrieved\_context"
❌ "Be factual"

**Structure complex requirements**

```python
guideline = """The response must:
- Include a greeting if first message
- Address the user's specific question
- End with an offer to help further
- Not exceed 150 words"""
```
