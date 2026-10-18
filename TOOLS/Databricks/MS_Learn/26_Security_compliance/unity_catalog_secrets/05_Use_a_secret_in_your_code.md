---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/unity_catalog_secrets/05_Use_a_secret_in_your_code"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/secrets/unity-catalog-secrets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Secrets in Unity Catalog - Use a secret in your code

[← Read a secret](<04_Read_a_secret.md>) · [Manage permissions on secrets →](<06_Manage_permissions_on_secrets.md>) · section 5/8 of [Secrets in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Store, govern, and access secrets such as credentials, tokens, and API keys as a securable object in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/secrets/unity-catalog-secrets](https://learn.microsoft.com/en-us/azure/databricks/security/secrets/unity-catalog-secrets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you read a Unity Catalog secret with `dbutils.secrets.get`, pass the returned value to your application code. `dbutils` redacts the value in cell output and logs, so you can use it without exposing it.

The following example uses a secret as a bearer token to call an external API:

```python
import requests

api_key = dbutils.secrets.get(catalog="main", schema="default", key="service_api_key")

response = requests.get(
    "https://api.example.com/v1/resource",
    headers={"Authorization": f"Bearer {api_key}"},
)
response.raise_for_status()
```

The following example retrieves a secret value and passes it to `dbutils.credentials.getServiceCredentialsProvider` to configure a boto3 session for the AWS SDK. A service credential name is not itself sensitive, so this example stores one in a secret only to illustrate chaining a retrieved secret value into another SDK call. For more information about service credentials, see [Use Unity Catalog service credentials to connect to external cloud services](<../../06_Data_guides/use_service_credentials.md>).

```python
import boto3

credential_name = dbutils.secrets.get(catalog="main", schema="default", key="service_credential_name")

boto3_session = boto3.Session(
    botocore_session=dbutils.credentials.getServiceCredentialsProvider(credential_name),
    region_name="your-aws-region",
)
sm = boto3_session.client("secretsmanager")
```
