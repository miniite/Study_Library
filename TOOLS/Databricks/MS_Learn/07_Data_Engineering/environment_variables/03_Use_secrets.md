---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/environment_variables/03_Use_secrets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/environment-variables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure environment variables for serverless jobs - Use secrets

[← Use `.env` files](<02_Use_env_files.md>) · [Configure environment variables with the Jobs API →](<04_Configure_environment_variables_wi.md>) · section 3/4 of [Configure environment variables for serverless jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to configure environment variables for application code that runs in serverless Lakeflow Jobs tasks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/environment-variables](https://learn.microsoft.com/en-us/azure/databricks/jobs/environment-variables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Environment variables for serverless jobs support workspace-level Azure Databricks secrets, which are organized into secret scopes. Use a secret reference to pass credentials or tokens to application code without storing the secret value in the job configuration or a `.env` file. To create a secret scope and add a secret, see [Secret management](<../../26_Security_compliance/secrets/_index.md>).

Set an environment variable's value to a secret reference in the following format:

```text
{{secrets/<scope-name>/<secret-name>}}
```

Replace `<scope-name>` with the secret scope name and `<secret-name>` with the secret's key in that scope. The reference must be the entire value. References embedded in a larger string, such as `Bearer {{secrets/production/service-token}}`, remain literal text.

In the UI, enter the reference as the value under **Variables**. In the Jobs API, use it as a value in `spec.variables`:

```json
{
  "SERVICE_TOKEN": "{{secrets/production/service-token}}"
}
```

To reference the same secret in a `.env` file, add the following line without quotation marks or spaces around the reference:

```text
SERVICE_TOKEN={{secrets/production/service-token}}
```

Azure Databricks resolves secret references when the task starts, using the job's **Run as** identity. The task receives the resolved secret value in its process environment. Application code reads it with `os.environ["SERVICE_TOKEN"]` in Python or `sys.env("SERVICE_TOKEN")` in Scala.

Azure Databricks attempts to redact secret values in notebook output, but redaction is best effort. Secrets that your application prints or writes to logs can appear in plaintext in compute logs, even when notebook output displays `[REDACTED]`. Avoid printing secret values or writing them to logs. See [Secret redaction](<../../26_Security_compliance/secrets/_index.md>).

The same [precedence rules](#env-files) apply to secret references. Only the resulting values are resolved. Job settings retain the secret references, not the resolved secret values.

If a referenced secret doesn't exist or the **Run as** identity lacks permission to read it, the task fails before the application code runs. Check the scope name, secret key, and secret scope permissions.

## Configure environment variables in the UI

On the job's **Tasks** tab, select a task. Use **Environment variables** to select or create an environment variable entry, such as `production`.

![Task edit form with environment variables field](<../../_media/jobs_env_vars_task_view_1fe8b4_8d3aec.png>)

In **Configure environment variables**, enter a name. Optionally, add key-value pairs under **Variables**, paths to `.env` files under **Files**, or both. You can also leave both sections empty. Click **Save**.

![Show environment variables modal](<../../_media/jobs_env_vars_modal_view_891031_dfe199.png>)
