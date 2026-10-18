---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sqltools_driver/04_Send_usage_logs_to_Databricks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sqltools-driver"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Driver for SQLTools for Visual Studio Code - Send usage logs to Databricks

[← Run an existing query](<03_Run_an_existing_query.md>) · [overview ↑](<_index.md>) · section 4/4 of [Databricks Driver for SQLTools for Visual Studio Code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to use the Databricks Driver for SQLTools along with Visual Studio Code to explore SQL objects and to run SQL queries in remote Databricks SQL warehouses.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sqltools-driver](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sqltools-driver); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you encounter issues while using the Databricks Driver for SQLTools, you can send usage logs and related information to Databricks Support by doing the following:

1. [Install the Databricks extension for Visual Studio Code](<../install.md>) on your local development machine.
2. Turn on logging by checking the **Logs: Enabled** setting, or setting `databricks.logs.enabled` to `true`, as described in [Settings for the Databricks IDE extension](<../settings.md>) Be sure to restart Visual Studio Code after you turn on logging.
3. Attempt to reproduce your issue.
4. From the **Command Palette** (**View > Command Palette** from the main menu), run the **Databricks: Open full logs** command.
5. Send the `Databricks Logs.log`, `databricks-cli-logs.json`, and `sdk-and-extension-logs.json` files that appear to Databricks Support.
6. Also copy the contents of the **Terminal** (**View > Terminal**) in the context of the issue, and send this content to Databricks Support.

The **Output** view (**View > Output, Databricks Logs**) shows truncated information if **Logs: Enabled** is checked or `databricks.logs.enabled` is set to `true`. To show more information, change the following settings, as described in [Settings for the Databricks IDE extension](<../settings.md>):

- **Logs: Max Array Length** or `databricks.logs.maxArrayLength`
- **Logs: Max Field Length** or `databricks.logs.maxFieldLength`
- **Logs: Truncation Depth** or `databricks.logs.truncationDepth`

## Additional resources

- [SQLTools documentation](https://vscode-sqltools.mteixeira.dev/en/contributing/documentation/)
- [Databricks Driver for SQLTools](https://github.com/databricks/sqltools-databricks-driver) on GitHub
