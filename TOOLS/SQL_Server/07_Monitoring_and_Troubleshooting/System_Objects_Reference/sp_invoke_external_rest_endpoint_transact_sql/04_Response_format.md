---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sp_invoke_external_rest_endpoint_transact_sql/04_Response_format"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sys.sp_invoke_external_rest_endpoint (Transact-SQL) - Response format

[← Permissions](<03_Permissions.md>) · [Allowed endpoints →](<05_Allowed_endpoints.md>) · section 4/11 of [sys.sp_invoke_external_rest_endpoint (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/11)** - The sp_invoke_external_rest_endpoint stored procedure invokes an HTTPS REST endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Response of the HTTP call and the resulting data sent back by the invoked endpoint is available through the *@response* output parameter. *@response* might contain a JSON document with the following schema:

```json
{
  "response": {
    "status": {
      "http": {
        "code": "",
        "description": ""
      }
    },
    "headers": {}
  },
  "result": {}
}
```

Specifically:

- *response*: a JSON object that contains the HTTP result and other response metadata.
- *result*: the JSON payload returned by the HTTP call. Omitted if the received HTTP result is a 204 (`No Content`).

Or the *@response* might contain an XML document with the following schema:

```xml
<output>
    <response>
        <status>
            <http code="" description=" " />
        </status>
        <headers>
            <header key="" value="" />
            <header key="" value="" />
        </headers>
    </response>
    <result>
    </result>
</output>
```

Specifically:

- *response*: an XML object that contains the HTTP result and other response metadata.
- *result*: the XML payload returned by the HTTP call. Omitted if the received HTTP result is a 204 (`No Content`).

In the `response` section, aside from the HTTP status code and description, the entire set of received response headers are provided in the `headers` object. The following example shows a `response` section in JSON (also the structure for text responses):

```json
"response": {
  "status": {
    "http": {
      "code": 200,
      "description": "OK"
    }
  },
  "headers": {
    "Date": "Thu, 08 Sep 2022 21:51:22 GMT",
    "Content-Length": "1345",
    "Content-Type": "application\/json; charset=utf-8",
    "Server": "Kestrel",
    "Strict-Transport-Security": "max-age=31536000; includeSubDomains"
    }
  }
```

And the following example shows a `response` section in XML:

```xml
<response>
    <status>
        <http code="200" description="OK" />
    </status>
    <headers>
        <header key="Date" value="Tue, 01 Apr 1976 21:12:04 GMT" />
        <header key="Content-Length" value="2112" />
        <header key="Content-Type" value="application/xml" />
        <header key="Server" value="Windows-Azure-Blob/1.0 Microsoft-HTTPAPI/2.0" />
        <header key="x-ms-request-id" value="31536000-64bi-64bi-64bi-31536000" />
        <header key="x-ms-version" value="2021-10-04" />
        <header key="x-ms-creation-time" value="Wed, 19 Apr 2023 22:17:33 GMT" />
        <header key="x-ms-server-encrypted" value="true" />
    </headers>
</response>
```
