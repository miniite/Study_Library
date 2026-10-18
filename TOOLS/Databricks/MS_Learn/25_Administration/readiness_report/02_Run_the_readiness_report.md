---
id: "TOOLS/Databricks/MS_Learn/25_Administration/readiness_report/02_Run_the_readiness_report"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/readiness-report"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic identity management readiness report - Run the readiness report

[← About divergences + Issues the report detects](<01_About_divergences_Issues_the_repor.md>) · [Interpret the report output →](<03_Interpret_the_report_output.md>) · section 2/4 of [Automatic identity management readiness report](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Find external ID and group membership divergences between Azure Databricks and your identity provider with the automatic identity management readiness report.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/readiness-report](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/readiness-report); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Log in to the Azure Databricks account console as an account admin.
2. Go to **Security** > **Identity provider setup**.
3. In the **Identity management** section, start a new scan. You can start a scan regardless of whether automatic identity management is enabled.
4. Wait for the scan to finish processing. This can take from a few minutes to several hours, depending on the size of your account.
5. When the scan is complete, open the scan results in the same section.

After a scan completes, you can request a new scan. To recheck a single principal, click **Refresh** on the principal. After you resolve the issue, the principal no longer appears in the misconfigurations list.

You can also download a CSV of the entire scan results or of a single category's results. See [Interpret the report output](#interpret-output) for how to read the CSV.
