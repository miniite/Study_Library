---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_server/05_Crash_recovery"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/deploy/agent-server"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent Server - Crash recovery

[← Run state](<04_Run_state.md>) · [Request-user authorization →](<06_Request_user_authorization.md>) · section 5/7 of [Agent Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - AgentKit is the Agent Bricks library for building agents. Its agent server serves agents through the invocation API, with background runs and crash recovery.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/deploy/agent-server](https://learn.microsoft.com/en-us/azure/databricks/agents/deploy/agent-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To recover runs that a worker crash or restart interrupts, register a recovery handler with `@app.recover`. When a deployed server detects that a run's heartbeats have stopped, it starts a replacement attempt on an available worker and calls the recovery handler with the original input.

```python
@app.recover
async def recover(input, context: InvocationContext) -> dict:
    # Resume from the agent's last checkpoint in the session store,
    # or replay the input if that's safe for your agent.
    return await resume_my_agent(input, session_id=context.session_id)
```

If you don't register a recovery handler, automatic recovery is turned off, and the server logs a warning when it starts.

Recovery works as follows:

- **When recovery starts**: Each running attempt sends a heartbeat every few seconds. If the heartbeats stop, for example because the worker crashes, restarts, or is replaced during a redeployment, the server detects the stale run within seconds and starts a replacement attempt.
- **When recovery doesn't start**: If your handler raises an exception, the invocation fails and the server doesn't retry it. Recovery covers interrupted workers, not errors in your agent code.
- **Number of attempts**: The server doesn't limit the number of recovery attempts. Each replacement attempt increases `context.attempt` by one. To stop after a number of attempts, check `context.attempt` in your recovery handler and raise an error.
- **Manual recovery**: You can't trigger recovery manually. Resending a request with the same invocation ID returns the existing invocation instead of starting a new attempt.

Recovery can run your agent code more than one time for the same invocation. An interrupted attempt might have already called external systems before the replacement attempt starts, so make those calls idempotent.
