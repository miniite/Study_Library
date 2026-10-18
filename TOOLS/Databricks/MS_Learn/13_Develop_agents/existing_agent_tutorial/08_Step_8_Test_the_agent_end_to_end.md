---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/existing_agent_tutorial/08_Step_8_Test_the_agent_end_to_end"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/existing-agent-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Add sessions and memory to an existing agent - Step 8: Test the agent end to end

[← Step 7: Grant your deployed agent access](<07_Step_7_Grant_your_deployed_agent_a.md>) · [overview ↑](<_index.md>) · section 8/8 of [Tutorial: Add sessions and memory to an existing agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Add Azure Databricks agent sessions, memory, and memory pipelines to an existing OpenAI Agents SDK, LangGraph, or custom Python agent with the AgentKit SDK.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/existing-agent-tutorial](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/existing-agent-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Call `handle_message` with `user_id="test-user"` and `conversation_id="conversation-1"`, and share a durable preference, such as "I prefer email over phone, and I'm in the Pacific time zone." If you followed the steps for other frameworks, call `start_conversation("test-user", "conversation-1")` first. Send a follow-up message in the same conversation, and confirm that the agent has the earlier context.
2. Confirm that the session store holds the conversation:

   ```bash
   agentbricks sessions items list --store support-agent-sessions --session-id conversation-1
   ```
3. Start a memory pipeline run and wait until its `state` is `SUCCEEDED`, as in [Step 6](#step-6-create-a-memory-pipeline).
4. Confirm that the memory store holds the preference for the test user:

   ```bash
   agentbricks memory entries search --store support-agent-memory --actor-id test-user --query "contact preferences"
   ```
5. Start a new conversation for `test-user` with `conversation_id="conversation-2"`, and ask "How should you contact me?" The agent answers from memory.

## Troubleshooting

- **`PERMISSION_DENIED` (HTTP 403) from the deployed agent.** The agent's service principal can't access a store. Grant it access, as in [Step 7](#step-7-grant-your-deployed-agent-access).
- **A pipeline run succeeds but writes no entries.** Confirm that the session store holds user and assistant messages in a shape that the pipeline reads. A pipeline skips tool calls, tool results, and LangGraph checkpoints. A run processes only an actor's sessions since that actor's last successful run.
- **The agent doesn't recall distilled memories.** Confirm that the agent searches memory with the same `actor_id` that its sessions use.
- **Starting a run fails with `ABORTED`.** Another run of the pipeline is in progress. Wait for it to finish, then start a new run.

## Clean up

To delete the resources that this tutorial created, run the following. Deleting a store deletes everything in it.

```bash
agentbricks memory pipeline delete <pipeline-id>
agentbricks sessions stores delete support-agent-sessions
agentbricks memory stores delete support-agent-memory
```

## Next steps

- [Agent sessions](<../managed_sessions/_index.md>)
- [Agent memory](<../managed_memory/_index.md>)
- [Agent memory pipelines](<../memory_pipelines/_index.md>)
- [Agent Bricks CLI](<../agent_bricks_cli/_index.md>)
