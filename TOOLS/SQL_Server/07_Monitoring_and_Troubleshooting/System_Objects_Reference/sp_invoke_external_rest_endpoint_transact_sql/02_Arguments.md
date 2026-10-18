---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sp_invoke_external_rest_endpoint_transact_sql/02_Arguments"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sys.sp_invoke_external_rest_endpoint (Transact-SQL) - Arguments

[← Ways to mitigate risk of unauthorized access or transfer of data](<01_Ways_to_mitigate_risk_of_unauthori.md>) · [Permissions →](<03_Permissions.md>) · section 2/11 of [sys.sp_invoke_external_rest_endpoint (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/11)** - The sp_invoke_external_rest_endpoint stored procedure invokes an HTTPS REST endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### [ @url = ] N'*url*'

URL of the HTTPS REST endpoint to be called. *@url* is **nvarchar(4000)** with no default.

#### [ @payload = ] N'*payload*'

Unicode string in a JSON, XML, or TEXT format that contains the payload to send to the HTTPS REST endpoint. Payloads must be a valid JSON document, a well formed XML document, or text. *@payload* is **nvarchar(max)** with no default.

#### [ @headers = ] N'*headers*'

Headers that must be sent as part of the request to the HTTPS REST endpoint. Headers must be specified using a flat JSON (a JSON document without nested structures) format. Headers defined in the [Forbidden headers name](https://developer.mozilla.org/en-US/docs/Glossary/Forbidden_request_header) list are ignored even if explicitly passed in the *@headers* parameter; their values are discarded or replaced with system-supplied values when starting the HTTPS request.

The *@headers* parameter is **nvarchar(4000)** with no default.

#### [ @method = ] N'*method*'

HTTP method for calling the URL. Must be one of the following values: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`. *@method* is **nvarchar(6)** with `POST` as default value.

#### [ @timeout = ] *timeout*

Time in seconds allowed for the HTTPS call to run. If the full HTTP request and response can't be sent and received within the defined timeout in seconds, the stored procedure execution is halted, and an exception is raised. Timeout starts when the HTTP connection starts and ends when the response, and payload included if any, has been received. *@timeout* is a positive **smallint** with a default value 30. Accepted values: 1 to 230.

If the *@retry_count* parameter is specified, the *@timeout* parameter acts as the cumulative timeout for the procedure.

#### [ @credential = ] N'*credential*'

Indicate which DATABASE SCOPED CREDENTIAL object is used to inject authentication info in the HTTPS request. *@credential* is **sysname** with no default value.

#### [ @response = ] N'*response*' OUTPUT

Allow the response received from the called endpoint to be passed into the specified variable. *@response* is **nvarchar(max)**.

#### [ @retry_count = ] *retry_count*

Specifies how many times the stored procedure retries connecting to the specified endpoint if there's an error. *@retry_count* is a positive **tinyint** with a default value of 0. Accepted values: 0 to 10, with 0 bypassing all retry logic. The retry interval is determined using the `Retry-After` header if it is present. If the header is absent, the system applies an exponential backoff strategy for specific error codes. In all other cases, a default delay of 200 milliseconds is used.

## Return value

Execution returns `0` if the HTTPS call was done and the HTTP status code received is a 2xx status code (`Success`). If the HTTP status code received isn't in the 2xx range, the return value is the HTTP status code received. If the HTTPS call can't be done at all, an exception is thrown.
