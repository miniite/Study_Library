---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/create_custom_tool/02_Step_2_Create_and_test_a_function"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/create-custom-tool"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create agent tools using Unity Catalog functions - Step 2: Create and test a function

[← Requirements](<01_Requirements.md>) · [Step 3: Use the function in your agent →](<03_Step_3_Use_the_function_in_your_ag.md>) · section 2/5 of [Create agent tools using Unity Catalog functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Create and test a Unity Catalog function, then use UCFunctionToolkit to add it to a Python agent as a tool.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/create-custom-tool](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/create-custom-tool); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use [`DatabricksFunctionClient`](https://docs.unitycatalog.io/ai/client/#databricks-function-client) to create and test the function. Replace `my_catalog` and `my_schema` with an existing catalog and schema where you can create functions. This example creates `add_numbers`; choose a different name if it already exists.

```python
from unitycatalog.ai.core.databricks import DatabricksFunctionClient

client = DatabricksFunctionClient()
CATALOG = "my_catalog"
SCHEMA = "my_schema"

def add_numbers(number_1: float, number_2: float) -> float:
    """Add two numbers.

    Args:
        number_1: The first number to add.
        number_2: The second number to add.

    Returns:
        The sum of the two numbers.
    """
    return number_1 + number_2

client.create_python_function(func=add_numbers, catalog=CATALOG, schema=SCHEMA)

result = client.execute_function(
    function_name=f"{CATALOG}.{SCHEMA}.add_numbers",
    parameters={"number_1": 2.0, "number_2": 3.0},
)
if result.error:
    raise RuntimeError(result.error)
print(result.value)  # 5.0
```
