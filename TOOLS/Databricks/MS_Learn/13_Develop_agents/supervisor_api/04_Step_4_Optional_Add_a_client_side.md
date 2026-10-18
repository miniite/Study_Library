---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/supervisor_api/04_Step_4_Optional_Add_a_client_side"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/supervisor-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supervisor API (deprecated) - Step 4 (Optional): Add a client-side function tool

[← Step 3 (Optional): Connect to third party services with system managed connections](<03_Step_3_Optional_Connect_to_third_p.md>) · [Step 5: Enable tracing →](<05_Step_5_Enable_tracing.md>) · section 4/8 of [Supervisor API (deprecated)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Learn how to use the Supervisor API to build custom agents with hosted tools, background mode, and model portability.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/supervisor-api](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/supervisor-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use `function` tools when you want your application to execute custom logic alongside Azure Databricks-hosted tools. Declare a function tool with `type: "function"`, a `name`, an optional `description`, and a JSON Schema `parameters` object:

```python
response = client.responses.create(
  model="databricks-claude-sonnet-4-5",
  input=[{"type": "message", "role": "user", "content": "<user prompt>"}],
  tools=[
    {
      "type": "function",
      "name": "<client-side-function-name>",
      "description": "<description of what this function does>",
      "parameters": {
        "type": "object",
        "properties": {"<param-name>": {"type": "string"}},
        "required": ["<param-names>"],
        "additionalProperties": False,
      },
    }
  ],
)
```

The Supervisor API doesn't store conversation state between requests, so a client-side function call takes two turns:

1. **Turn 1.** The model returns a `function_call` item (for example, "call `get_weather` with `location=Paris`") instead of a final answer.
2. **Your code** runs the function locally and produces a result.
3. **Turn 2.** Call `responses.create()` again, passing the original input plus the model's `function_call` plus a new `function_call_output` with your result. The model uses the result to produce the final answer.

Client-side function tool example

```python
import json
from databricks_openai import DatabricksOpenAI

client = DatabricksOpenAI(use_ai_gateway=True)
MODEL = "databricks-claude-sonnet-4-5"

GET_WEATHER = {
    "type": "function",
    "name": "get_weather",
    "description": "Get the current weather for a location.",
    "parameters": {
        "type": "object",
        "properties": {"location": {"type": "string"}},
        "required": ["location"],
        "additionalProperties": False,
    },
}

def run_get_weather(args):
    return json.dumps({
        "location": args["location"],
        "temp_c": 18,
        "condition": "sunny",
    })

CLIENT_TOOLS = {"get_weather": run_get_weather}
TOOLS = [GET_WEATHER]

input_list = [{"role": "user", "content": "What's the weather in Paris?"}]

# Turn 1 — model emits a function_call
resp = client.responses.create(model=MODEL, input=input_list, tools=TOOLS)

# Echo the model's turn into history, then execute pending client function_calls
input_list += [item.model_dump() for item in resp.output]
for item in resp.output:
    if item.type == "function_call" and item.name in CLIENT_TOOLS:
        args = json.loads(item.arguments)
        # Execute the client-side function with the model's arguments
        # and append the result so the model can use it on the next turn.
        tool_output = CLIENT_TOOLS[item.name](args)
        input_list.append({
            "type": "function_call_output",
            "call_id": item.call_id,
            "output": tool_output,
        })

# Turn 2 — model produces the final answer using the tool result
final = client.responses.create(model=MODEL, input=input_list, tools=TOOLS)
print(final.output_text)
```

For more patterns (streaming, hosted plus client tools, MCP approval, troubleshooting), see the [Supervisor API client-side function calling skill](https://github.com/databricks/app-templates/blob/main/.claude/skills/supervisor-api-client-function-calling/SKILL.md).
