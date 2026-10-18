---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_node/10_HTTP_triggers_HTTP_request"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Node.js developer reference - HTTP triggers - HTTP request

[← HTTP triggers](<09_HTTP_triggers.md>) · [HTTP triggers - HTTP response →](<11_HTTP_triggers_HTTP_response.md>) · section 10/24 of [Azure Functions Node.js developer reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/24)** - Develop Azure Functions using JavaScript and TypeScript with the @azure/functions npm package, including programming models, triggers, bindings, and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Access the request in several ways:

- **As the second argument to your function:**

  #### [JavaScript](#tab/javascript)

  ```javascript
  module.exports = async function (context, request) {
      context.log(`Http function processed request for url "${request.url}"`);
  ```

  #### [TypeScript](#tab/typescript)

  ```typescript
  const httpTrigger: AzureFunction = async function (context: Context, request: HttpRequest): Promise<void> {
      context.log(`Http function processed request for url "${request.url}"`);
  ```

  ***

- **From the `context.req` property:**

  #### [JavaScript](#tab/javascript)

  ```javascript
  module.exports = async function (context, request) {
      context.log(`Http function processed request for url "${context.req.url}"`);
  ```

  #### [TypeScript](#tab/typescript)

  ```typescript
  const httpTrigger: AzureFunction = async function (context: Context, request: HttpRequest): Promise<void> {
      context.log(`Http function processed request for url "${context.req.url}"`);
  ```

  ***

- **From the named input bindings:** This option works the same as any non-HTTP binding. The binding name in `function.json` must match the key on `context.bindings`, or "request1" in the following example:

  ```json
  {
    "name": "request1",
    "type": "httpTrigger",
    "direction": "in",
    "authLevel": "anonymous",
    "methods": ["get", "post"]
  }
  ```

  #### [JavaScript](#tab/javascript)

  ```javascript
  module.exports = async function (context, request) {
      context.log(`Http function processed request for url "${context.bindings.request1.url}"`);
  ```

  #### [TypeScript](#tab/typescript)

  ```typescript
  const httpTrigger: AzureFunction = async function (context: Context, request: HttpRequest): Promise<void> {
      context.log(`Http function processed request for url "${context.bindings.request1.url}"`);
  ```

  ***

The `HttpRequest` object has the following properties:

| Property | Type | Description |
| --- | --- | --- |
| **`method`** | `string` | HTTP request method used to invoke this function. |
| **`url`** | `string` | Request URL. |
| **`headers`** | `Record<string, string>` | HTTP request headers. This object is case sensitive. Use `request.getHeader('header-name')` instead, which is case insensitive. |
| **`query`** | `Record<string, string>` | Query string parameter keys and values from the URL. |
| **`params`** | `Record<string, string>` | Route parameter keys and values. |
| **`user`** | `HttpRequestUser \| null` | Object representing logged-in user, either through Functions authentication, SWA Authentication, or null when no such user is logged in. |
| **`body`** | `Buffer \| string \| any` | If the media type is "application/octet-stream" or "multipart/\*", `body` is a Buffer. If the value is a JSON parse-able string, `body` is the parsed object. Otherwise, `body` is a string. |
| **`rawBody`** | `string` | The body as a string. Despite the name, this property doesn't return a Buffer. |
| **`bufferBody`** | `Buffer` | The body as a buffer. |

You can access the request as the first argument to your handler for an HTTP triggered function.

**JavaScript**

```javascript
async (request, context) => {
    context.log(`Http function processed request for url "${request.url}"`);
```

**TypeScript**

```typescript
async function helloWorld1(request: HttpRequest, context: InvocationContext): Promise<HttpResponseInit> {
    context.log(`Http function processed request for url "${request.url}"`);
```

---

The `HttpRequest` object has the following properties:

| Property | Type | Description |
| --- | --- | --- |
| **`method`** | `string` | HTTP request method used to invoke this function. |
| **`url`** | `string` | Request URL. |
| **`headers`** | [`Headers`](https://developer.mozilla.org/docs/Web/API/Headers) | HTTP request headers. |
| **`query`** | [`URLSearchParams`](https://developer.mozilla.org/docs/Web/API/URLSearchParams) | Query string parameter keys and values from the URL. |
| **`params`** | `Record<string, string>` | Route parameter keys and values. |
| **`user`** | `HttpRequestUser \| null` | Object representing logged-in user, either through Functions authentication, SWA Authentication, or null when no such user is logged in. |
| **`body`** | [`ReadableStream \| null`](https://developer.mozilla.org/docs/Web/API/ReadableStream) | Body as a readable stream. |
| **`bodyUsed`** | `boolean` | A boolean indicating if the body is already read. |

To access a request or response's body, use the following methods:

| Method | Return Type |
| --- | --- |
| **`arrayBuffer()`** | [`Promise<ArrayBuffer>`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/ArrayBuffer) |
| **`blob()`** | [`Promise<Blob>`](https://developer.mozilla.org/docs/Web/API/Blob) |
| **`formData()`** | [`Promise<FormData>`](https://developer.mozilla.org/docs/Web/API/FormData) |
| **`json()`** | `Promise<unknown>` |
| **`text()`** | `Promise<string>` |

> **Note**
> You can run the body functions only once. Subsequent calls resolve with empty strings or ArrayBuffers.

<a name="response-object"></a>
