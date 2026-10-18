---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sp_invoke_external_rest_endpoint_transact_sql/08_Remarks"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sys.sp_invoke_external_rest_endpoint (Transact-SQL) - Remarks

[← Credentials](<07_Credentials.md>) · [Best practices →](<09_Best_practices.md>) · section 8/11 of [sys.sp_invoke_external_rest_endpoint (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/11)** - The sp_invoke_external_rest_endpoint stored procedure invokes an HTTPS REST endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Wait type

When `sp_invoke_external_rest_endpoint` is waiting for the call to the invoked service to complete, it reports an `HTTP_EXTERNAL_CONNECTION` wait type.

### HTTPS and TLS

Only endpoints that are configured to use HTTPS with TLS encryption protocol are supported.

### HTTP redirects

`sp_invoke_external_rest_endpoint` doesn't automatically follow any HTTP redirect received as a response from the invoked endpoint.

### HTTP headers

`sp_invoke_external_rest_endpoint` automatically injects the following headers in the HTTP request:

- *content-type*: set to `application/json; charset=utf-8`
- *accept*: set to `application/json`
- *user-agent*: set `<EDITION>/<PRODUCT VERSION>` for example: `SQL Azure/12.0.2000.8`

While *user-agent* is always overwritten by the stored procedure, the *content-type* and *accept* header values can be user defined via the *@headers* parameter. Only the media type directive is allowed to be specified in the content-type and specifying the charset or boundary directives isn't possible.

#### Request and response payload supported [media types](https://developer.mozilla.org/en-US/docs/Glossary/MIME_type)

The following are accepted values for the header *content-type*.

- `application/json`
- `application/vnd.microsoft.*.json`
- `application/xml`
- `application/vnd.microsoft.*.xml`
- `application/vnd.microsoft.*+xml`
- `application/x-www-form-urlencoded`
- `text/*`

For the *accept* header, the following are the accepted values.

- `application/json`
- `application/xml`
- `text/*`

For more information on text header types, see the [text type registry at IANA](https://www.iana.org/assignments/media-types/media-types.xhtml#text).

> **Note**
> If you're testing invocation of the REST endpoint with other tools, like [cURL](https://curl.se/) or any modern REST client like [Insomnia](https://insomnia.rest/), make sure to include the same headers that are automatically injected by `sp_invoke_external_rest_endpoint` to have the same behavior and results.

## Retry count logic

If setting the *@retry_count* parameter, the request will be retried when the following errors are encountered:

### HTTP Errors

| HTTP Status Code | Error | Description |
|-------------|------------|-------------|
| 408 | Request Timeout | The client didn't produce a request within the server's time limit or the server timed out waiting. |
| 429 | Too Many Requests | The client is being rate-limited. Retry time based on the "Retry-After" header value if provided. |
| 500 | Internal Server Error | Generic server error. |
| 502 | Bad Gateway | The server received an invalid response from a backend. |
| 503 | Service Unavailable | Indicates a temporary overload or downtime. |
| 504 | Gateway Timeout | The server didn't get a timely response. |
