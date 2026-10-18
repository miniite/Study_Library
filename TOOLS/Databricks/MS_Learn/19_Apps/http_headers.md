---
id: "TOOLS/Databricks/MS_Learn/19_Apps/http_headers"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/http-headers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access HTTP headers passed to Databricks apps

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/http-headers)

<!-- explainer:start -->
> **From Microsoft Learn** - This article explains which HTTP headers are passed to your app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/http-headers](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/http-headers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks Apps passes specific `X-Forwarded-*` HTTP headers from the reverse proxy to your app. Use these headers to access information about the original request, such as the client IP address or protocol.

Databricks Apps includes the following `X-Forwarded-*` headers in requests that are forwarded from the reverse proxy to your app:

| Header | Description |
| --- | --- |
| `X-Forwarded-Host` | The original host or domain requested by the client. |
| `X-Forwarded-Preferred-Username` | The user name provided by the IdP. |
| `X-Forwarded-User` | The user identifier provided by the IdP. |
| `X-Forwarded-Email` | The user email provided by the IdP. |
| `X-Real-Ip` | The IP address of the client that made the original request. |
| `X-Request-Id` | The UUID of the request. |

## Access headers in code

You can access forwarded headers in your app code using the request object provided by your web framework. The example below shows how to retrieve the `X-Forwarded-User` header using popular Python frameworks:

**Flask**

```python
from flask import Flask, request

app = Flask(__name__)

@app.route("/")
def index():
    user = request.headers.get("x-forwarded-user")
    return f"Hello, {user}!"
```

**FastAPI**

```python
from fastapi import FastAPI, Request

app = FastAPI()

@app.get("/")
async def index(request: Request):
    user = request.headers.get("x-forwarded-user")
    return {"message": f"Hello, {user}!"}
```

These headers are only available when the app runs inside Databricks Apps. When testing locally, you must simulate or manually include them.
