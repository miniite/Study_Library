---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_gmail_email_sender/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-gmail-email-sender"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Gmail email sender operator - Requirements

[← overview](<_index.md>) · [Step 2: Write the `run()` function →](<02_Step_2_Write_the_run_function.md>) · section 1/4 of [Tutorial: Gmail email sender operator](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Build a python-run-function operator for Lakeflow Designer that sends a DataFrame as a CSV email attachment through Gmail SMTP, using secrets for credentials.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-gmail-email-sender](https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-gmail-email-sender); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- A Azure Databricks workspace with access to create secret scopes.
- A Gmail account with a [Google App Password](https://support.google.com/accounts/answer/185833) (required when multifactor authentication (MFA) is enabled).
- The [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) installed on your local development machine.

## Step 1: Set up secrets

Store your Gmail credentials in a Azure Databricks secret scope so the operator can retrieve them at runtime.

1. Create a secret scope using the Azure Databricks CLI:

   ```bash
   databricks secrets create-scope my_email_scope
   ```
2. Store your Gmail App Password in the scope:

   ```bash
   databricks secrets put-secret my_email_scope gmail_app_password
   ```

   You're prompted to enter the secret value. Paste your Gmail App Password and save.
