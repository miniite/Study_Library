---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_gmail_email_sender/02_Step_2_Write_the_run_function"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-gmail-email-sender"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Gmail email sender operator - Step 2: Write the `run()` function

[← Requirements](<01_Requirements.md>) · [Step 3: Test the function →](<03_Step_3_Test_the_function.md>) · section 2/4 of [Tutorial: Gmail email sender operator](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Build a python-run-function operator for Lakeflow Designer that sends a DataFrame as a CSV email attachment through Gmail SMTP, using secrets for credentials.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-gmail-email-sender](https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-gmail-email-sender); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `python-run-function` operator type requires a `run()` function with this signature:

```python
def run(config: Dict[str, Any], inputs: Dict[str, Any], spark) -> Dict[str, Any]:
```

- **`config`**: Configuration values provided by the user in the Lakeflow Designer UI.
- **`inputs`**: Input DataFrames keyed by port name.
- **`spark`**: The active Spark session.

The function must return a dictionary of output DataFrames keyed by output port name.

Define and test the function in a notebook cell. When `is_preview` is set, the function skips its side effects and returns the input unchanged:

```python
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
