---
id: "TOOLS/Databricks/MS_Learn/11_Genie/monitor/03_Debug_responses_with_Genie_Code"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/monitor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Test and monitor a Genie Agent - Debug responses with Genie Code

[← Review responses](<02_Review_responses.md>) · [Monitor the agent →](<04_Monitor_the_agent.md>) · section 3/5 of [Test and monitor a Genie Agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Test a Genie Agent with real world questions, review and edit generated SQL, and monitor usage and feedback to keep the agent accurate over time.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/monitor](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/monitor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When Genie returns an incorrect answer, use Genie Code to diagnose the problem and improve the agent's context:

1. Open Genie Code from the response.
2. Describe the problem and the behavior you want.
3. Review the context changes that Genie Code proposes, and accept the ones you want to keep.

Tip

Tell [Genie Code](<../genie_code.md>) to do this for you:

```
The Genie Agent is using calendar quarters instead of our fiscal calendar. Update its context to use our fiscal quarters: Q1 is February through April, Q2 is May through July, Q3 is August through October, and Q4 is November through January.
```

You can also use Genie Code to save semantic context from a conversation. After users introduce new terms or correct Genie's behavior, ask Genie Code to capture what it learned. Review each suggestion and accept the context you want to add to the agent.
