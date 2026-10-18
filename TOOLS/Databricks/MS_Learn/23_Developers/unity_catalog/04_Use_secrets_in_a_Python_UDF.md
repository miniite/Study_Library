---
id: "TOOLS/Databricks/MS_Learn/23_Developers/unity_catalog/04_Use_secrets_in_a_Python_UDF"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL and Python user-defined functions (UDFs) in Unity Catalog - Use secrets in a Python UDF

[← Use a named handler in a scalar Python UDF](<03_Use_a_named_handler_in_a_scalar_Py.md>) · [Extend UDFs using custom dependencies →](<05_Extend_UDFs_using_custom_dependenc.md>) · section 4/10 of [SQL and Python user-defined functions (UDFs) in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/10)** - Create, govern, and share scalar and Batch Python and SQL UDFs in Unity Catalog, with custom dependencies, secrets, and service credentials.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/udf/unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Scalar and Batch Unity Catalog Python UDFs can access secrets declared in the `SECRETS` clause. The UDF definition must explicitly set `environment_version` to `6` or above. A Unity Catalog secret uses a three-part name (`catalog.schema.secret`) and is distinct from a workspace-level Azure Databricks secret. For compute support, permissions, and the dedicated-compute column-mask exception, see [UDF requirements and permissions](<../../26_Security_compliance/unity_catalog_secrets/_index.md>).

To access a secret from a UDF:

1. Add the secret's three-part name to the `SECRETS` clause in the UDF definition. A UDF can retrieve only secrets declared in this clause.
2. In the UDF body, call `databricks.secrets.get()` with the catalog, schema, and secret name.

The following scalar UDF example uses a Unity Catalog secret as a hash-based message authentication code (HMAC) signing key. Use the same `SECRETS` clause with `PARAMETER STYLE PANDAS` to access declared secrets from a Batch UDF handler.

```sql
CREATE OR REPLACE FUNCTION main.default.sign_value(value STRING)
RETURNS STRING
LANGUAGE PYTHON
SECRETS (main.default.hmac_key)
ENVIRONMENT (
  environment_version = '6'
)
AS $$
import hashlib
import hmac
from databricks.secrets import get

key = get(catalog="main", schema="default", key="hmac_key")
return hmac.new(key.encode(), value.encode(), hashlib.sha256).hexdigest()
$$;
```

Warning

Do not return secret values from a UDF. Secret redaction helps reduce accidental exposure in errors and logs, but it does not prevent UDF code from exposing secret material in query results.
