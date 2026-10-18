---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_gmail_email_sender/03_Step_3_Test_the_function"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-gmail-email-sender"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Gmail email sender operator - Step 3: Test the function

[← Step 2: Write the `run()` function](<02_Step_2_Write_the_run_function.md>) · [Step 4: Build the YAML definition →](<04_Step_4_Build_the_YAML_definition.md>) · section 3/4 of [Tutorial: Gmail email sender operator](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Build a python-run-function operator for Lakeflow Designer that sends a DataFrame as a CSV email attachment through Gmail SMTP, using secrets for credentials.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-gmail-email-sender](https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-gmail-email-sender); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Test the function with a sample DataFrame in preview mode, which returns the input DataFrame unchanged and sends no email. Replace `<your-email@gmail.com>` with your Gmail address.

```python
test_df = spark.createDataFrame(
    [("Alice", 100), ("Bob", 200)],
    ["name", "amount"]
)

result = run(
    config={
        "is_preview": True,
        "sender_email": "<your-email@gmail.com>",
        "secret_scope": "my_email_scope",
        "secret_key": "gmail_app_password",
        "recipients": "alice@example.com",
        "subject": "Test",
        "body": "Test body"
    },
    inputs={"data": test_df},
    spark=spark
)

result["data"].show()
```

Note

The `secret_scope` and `secret_key` values in the config are the *names* of the secret scope and key you created in Step 1 -- not the actual password. The operator uses these names to retrieve the password from Azure Databricks secrets at runtime.

Important

Test with `is_preview` set to `True` first to verify the pass-through behavior without sending any email. When you're ready to test the actual email, set `is_preview` to `False`.
