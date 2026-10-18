---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_gmail_email_sender/04_Step_4_Build_the_YAML_definition"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-gmail-email-sender"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Gmail email sender operator - Step 4: Build the YAML definition

[← Step 3: Test the function](<03_Step_3_Test_the_function.md>) · [overview ↑](<_index.md>) · section 4/4 of [Tutorial: Gmail email sender operator](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Build a python-run-function operator for Lakeflow Designer that sends a DataFrame as a CSV email attachment through Gmail SMTP, using secrets for credentials.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-gmail-email-sender](https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-gmail-email-sender); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create a file called `gmail_email_sender.yaml` with the following content:

```yaml
schema: user-defined-operator-v0.1.0
id: gmail_email_sender
type: python-run-function
version: '1.0.0'
name: Gmail Email Sender
description: Sends the input DataFrame as a CSV attachment via Gmail SMTP to one or more recipients.

config:
  type: object
  properties:
    is_preview:
      type: boolean
      format: is_preview
      default: false
    sender_email:
      type: string
      title: Sender Email
      default: ''
      examples:
        - 'you@gmail.com'
      x-ui:
        widget: input
    secret_scope:
      type: string
      title: Secret Scope
      default: ''
      examples:
        - 'my_email_scope'
      x-ui:
        widget: input
    secret_key:
      type: string
      title: Secret Key
      default: ''
      examples:
        - 'gmail_app_password'
      x-ui:
        widget: input
    recipients:
      type: string
      title: Recipients
      default: ''
      examples:
        - 'alice@example.com, bob@example.com'
      x-ui:
        widget: textarea
        rows: 2
    subject:
      type: string
      title: Subject
      default: ''
      examples:
        - 'Designer Output Data'
      x-ui:
        widget: input
    body:
      type: string
      title: Email Body
      default: "Hello,\n\nAttached is the latest data.\n\nBest,\nDatabricks Workflow"
      x-ui:
        widget: textarea
        rows: 6
  required:
    - sender_email
    - secret_scope
    - secret_key
    - recipients
    - subject
  additionalProperties: false

ports:
  input:
    - name: data
      title: Input Data
      mime: application/vnd.databricks.dataframe
  output:
    - name: data
      title: Output Data
      mime: application/vnd.databricks.dataframe

run_function:
  type: inline
  code: |
    from typing import Dict, Any

    def run(config: Dict[str, Any], inputs: Dict[str, Any], spark) -> Dict[str, Any]:
        input_df = inputs["data"]

        if config.get("is_preview", False):
            return {"data": input_df}

        import smtplib
        import os
        from email.mime.multipart import MIMEMultipart
        from email.mime.text import MIMEText
        from email.mime.base import MIMEBase
        from email import encoders

        sender_email = config.get("sender_email", "")
        secret_scope = config.get("secret_scope", "")
        secret_key = config.get("secret_key", "")
        recipients_raw = config.get("recipients", "")
        subject = config.get("subject", "")
        body = config.get("body", "")

        if not sender_email:
            raise ValueError("Sender Email is required.")
        if not secret_scope or not secret_key:
            raise ValueError("Secret Scope and Secret Key are required.")
        if not recipients_raw:
            raise ValueError("At least one recipient is required.")

        recipients = [r.strip() for r in recipients_raw.split(",") if r.strip()]
        if not recipients:
            raise ValueError("At least one valid recipient email is required.")

        from pyspark.dbutils import DBUtils
        dbutils = DBUtils(spark)
        sender_password = dbutils.secrets.get(scope=secret_scope, key=secret_key)

        pdf = input_df.toPandas()
        file_path = "/tmp/designer_email_attachment.csv"
        pdf.to_csv(file_path, index=False)

        for recipient in recipients:
            msg = MIMEMultipart()
            msg["From"] = sender_email
            msg["To"] = recipient
            msg["Subject"] = subject
            msg.attach(MIMEText(body, "plain"))

            with open(file_path, "rb") as attachment:
                part = MIMEBase("application", "octet-stream")
                part.set_payload(attachment.read())
                encoders.encode_base64(part)
                part.add_header(
                    "Content-Disposition",
                    f"attachment; filename={os.path.basename(file_path)}",
                )
                msg.attach(part)

            with smtplib.SMTP_SSL("smtp.gmail.com", 465) as server:
                server.login(sender_email, sender_password)
                server.send_message(msg)

        if os.path.exists(file_path):
            os.remove(file_path)

        return {"data": input_df}
```

## Step 5: Save and register the operator

1. Save the YAML file to your Azure Databricks workspace. For example:

   ```
   /Workspace/Users/<user-name>/gmail_email_sender.yaml
   ```
2. Add the operator to your `.user_defined_operators.yaml` file:

   ```yaml
   operators:
     - /Workspace/Users/<user-name>/gmail_email_sender.yaml
   ```

For more information about registration options, see [Make your operator discoverable](<../user_operators/_index.md>).

## Permissions

Users who run a workflow containing this operator need `READ` access to the secret scope, or they can provide their own secret scope and key values in the operator configuration. Users also need read access to the YAML file in the workspace.

To grant access to the secret scope:

```bash
databricks secrets put-acl my_email_scope <user-or-group> READ
```

## Use the operator in Lakeflow Designer

After registration, the operator appears in Lakeflow Designer with an input port for your data source and configuration fields for sender email, secret scope, secret key, recipients, subject, and body.

When the workflow runs, the operator converts the input DataFrame to CSV, attaches it to an email, and sends it to each recipient. The DataFrame passes through unchanged to the output port, so you can chain additional operators downstream. During workflow preview, no email is sent.
