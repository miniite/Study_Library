---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/model_registry_webhooks/04_Security"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/model-registry-webhooks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Workspace Model Registry webhooks - Security

[← Webhook payload](<03_Webhook_payload.md>) · [Examples →](<05_Examples.md>) · section 4/5 of [Workspace Model Registry webhooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn about Workspace Model Registry webhooks in Azure Databricks. Listen for Model Registry events so your integrations can automatically trigger actions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/model-registry-webhooks](https://learn.microsoft.com/en-us/azure/databricks/mlflow/model-registry-webhooks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For security, Azure Databricks includes the X-Databricks-Signature in the header computed from the payload and the shared secret key associated with the webhook using the [HMAC with SHA-256 algorithm](https://en.wikipedia.org/wiki/HMAC).

In addition, you can include a standard Authorization header in the outgoing request by specifying one in the `HttpUrlSpec` of the webhook.

### Client verification

If a shared secret is set, the payload recipient should verify the source of the HTTP request by using the shared secret to HMAC-encode the payload, and then comparing the encoded value with the `X-Databricks-Signature` from the header. This is particularly important if SSL certificate validation is disabled (that is, if the `enable_ssl_verification` field is set to `false`).

Note

`enable_ssl_verification` is `true` by default. For self-signed certificates, this field must be `false`, and the destination server must disable certificate validation.

For security purposes, Databricks recommends that you perform secret validation with the HMAC-encoded portion of the payload. If you disable host name validation, you increase the risk that a request could be maliciously routed to an unintended host.

```python
import hmac
import hashlib
import json

secret = shared_secret.encode('utf-8')
signature_key = 'X-Databricks-Signature'

def validate_signature(request):
  if signature_key not in request.headers:
    raise Exception('No X-Signature. Webhook not be trusted.')

  x_sig = request.headers.get(signature_key)
  body = request.body.encode('utf-8')
  h = hmac.new(secret, body, hashlib.sha256)
  computed_sig = h.hexdigest()

  if not hmac.compare_digest(computed_sig, x_sig):
    raise Exception('X-Signature mismatch. Webhook not be trusted.')
```

### Authorization header for HTTP registry webhooks

If an Authorization header is set, clients should verify the source of the HTTP request by verifying the bearer token or authorization credentials in the Authorization header.

### IP allowlisting for job registry webhooks

To use a webhook that triggers job runs in a different workspace that has IP allowlisting enabled, you must [allowlist](<../../26_Security_compliance/ip_access_list_workspace.md>) the region NAT IP where the webhook is located to accept incoming requests.

If the webhook and the job are in the same workspace, you do not need to add any IPs to your allowlist.

If your job is located in an Azure multitenant region, see [IP addresses and domains for Azure Databricks services and assets](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region). For all other regions, contact your account team to identify the IPs you need to allowlist.

## Audit logging

If audit logging is enabled for your workspace, the following events are included in the audit logs:

- Create webhook
- Update webhook
- List webhook
- Delete webhook
- Test webhook
- Webhook trigger

### Webhook trigger audit logging

For webhooks with HTTP endpoints, the HTTP request sent to the URL specified for the webhook along with the URL and `enable_ssl_verification` values are logged.

For webhooks with job triggers, the `job_id` and `workspace_url` values are logged.
