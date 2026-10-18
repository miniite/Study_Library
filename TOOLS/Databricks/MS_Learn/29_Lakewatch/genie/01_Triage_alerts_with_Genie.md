---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/genie/01_Triage_alerts_with_Genie"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/genie/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Investigate with Genie - Triage alerts with Genie

[← overview](<_index.md>) · [Configure a Genie Agent for threat intel →](<02_Configure_a_Genie_Agent_for_threat.md>) · section 1/3 of [Investigate with Genie](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Use Databricks Genie with Lakewatch to triage security alerts, write detection logic, and investigate threats in natural language.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/genie/](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/genie/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Genie can triage a [security alert](<../alerts.md>) for you from the alert's detail page. When you select **Triage with Genie** on an alert, Genie works like a senior analyst: it builds an investigation plan, gathers the relevant context and evidence, reaches a verdict, and updates the alert with its findings.

The **Triage with Genie** button is available on security alerts only. It doesn't appear on [system errors](<../system_errors.md>).

### How Genie triages an alert

When you ask Genie to triage a security alert, it works through the following phases:

1. **Plans the investigation.** Genie states a short plan before it runs anything, including a few benign explanations to test alongside the malicious one, so you can follow its reasoning.
2. **Gathers context.** Genie reads the detection rule that produced the alert, reviews how often that rule has fired before to gauge how noisy it is, and examines the [signals](<../signals.md>) on the alert.
3. **Investigates the evidence.** Genie runs queries against your security data to test each explanation, pivoting on the entities in the alert, such as users, IP addresses, and hosts.
4. **Reaches a verdict.** Genie classifies the alert as a true positive, false positive, or benign positive, based on the evidence it gathered.
5. **Updates the alert.** Genie posts an investigation comment and sets the alert's classification, state, and assignee.

### Triage an alert

To triage a security alert with Genie:

1. Go to **Explore > Alerts** and open the security alert you want to investigate.
2. Select **Triage with Genie** at the top of the alert. Genie opens and starts the investigation. If you have triaged this alert before, the button reads **Resume triage** instead and reopens the earlier investigation.
3. Review the plan Genie proposes and follow along as it gathers context and runs its investigation queries.
4. Review the verdict and the comment Genie adds to the alert. Genie sets the classification, state, and assignee based on its findings, so confirm they match your assessment before you close the alert.

### What Genie produces

Genie records its investigation as a comment on the alert, structured for a reader who did not run the queries:

- **Summary**: The verdict and the primary root cause, in a few sentences.
- **Assessment**: The classification (true, false, or benign positive) and the resulting alert state.
- **Risk-based evidence**: A table of each finding that shaped the verdict, with the time frame and the data it came from.
- **Detection quality assessment**: An evaluation of the rule that fired, including any gap that caused a false positive and a recommended fix.
- **Next steps**: Recommended follow-up actions, separated into immediate and deferred work.

Genie also sets the alert's **classification**, **state**, and **assignee**, and saves the triage conversation to the alert so you can reopen it later to review or continue the investigation.

### Limitations

- Triage runs on security alerts only. The **Triage with Genie** button isn't available on system errors.
- Genie needs a running SQL warehouse to read the alert's events and run its investigation queries.
- Genie pivots on the alert's signals and the entities they reference, such as users, IP addresses, and hosts.
