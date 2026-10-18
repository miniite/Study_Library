---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_node/11_HTTP_triggers_HTTP_response"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Node.js developer reference - HTTP triggers - HTTP response

[← HTTP triggers - HTTP request](<10_HTTP_triggers_HTTP_request.md>) · [HTTP triggers - HTTP streams →](<12_HTTP_triggers_HTTP_streams.md>) · section 11/24 of [Azure Functions Node.js developer reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/24)** - Develop Azure Functions using JavaScript and TypeScript with the @azure/functions npm package, including programming models, triggers, bindings, and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can set the response in several ways. For example, you can use:

- **Set the `context.res` property:**

  #### [JavaScript](#tab/javascript)

  ```javascript
  module.exports = async function (context, request) {
      context.res = { body: `Hello, world!` };
  ```

  #### [TypeScript](#tab/typescript)

  ```typescript
  const httpTrigger: AzureFunction = async function (context: Context, request: HttpRequest): Promise<void> {
      context.res = { body: `Hello, world!` };
  ```

  ***

- **Return the response:** If your function is async and you set the binding name to `$return` in your `function.json`, you can return the response directly instead of setting it on `context`.

  ```json
  {
    "type": "http",
    "direction": "out",
    "name": "$return"
  }
  ```

  #### [JavaScript](#tab/javascript)

  ```javascript
  module.exports = async function (context, request) {
      return { body: `Hello, world!` };
  ```

  #### [TypeScript](#tab/typescript)

  ```typescript
  const httpTrigger: AzureFunction = async function (context: Context, request: HttpRequest): Promise<HttpResponseSimple> {
      return { body: `Hello, world!` };
  ```

  ***

- **Set the named output binding:** This option works the same as any non-HTTP binding. The binding name in `function.json` must match the key on `context.bindings`, or "response1" in the following example:

  ```json
  {
    "type": "http",
    "direction": "out",
    "name": "response1"
  }
  ```

  #### [JavaScript](#tab/javascript)

  ```javascript
  module.exports = async function (context, request) {
      context.bindings.response1 = { body: `Hello, world!` };
  ```

  #### [TypeScript](#tab/typescript)

  ```typescript
  const httpTrigger: AzureFunction = async function (context: Context, request: HttpRequest): Promise<void> {
      context.bindings.response1 = { body: `Hello, world!` };
  ```

  ***

- **Call `context.res.send()`:** This option is deprecated. It implicitly calls `context.done()` and you can't use it in an async function.

  #### [JavaScript](#tab/javascript)

  ```javascript
  module.exports = function (context, request) {
      context.res.send(`Hello, world!`);
  ```

  #### [TypeScript](#tab/typescript)

  ```typescript
  const httpTrigger: AzureFunction = function (context: Context, request: HttpRequest): void {
      context.res.send(`Hello, world!`);
  ```

  ***

If you create a new object when setting the response, that object must match the `HttpResponseSimple` interface, which has the following properties:

| Property | Type | Description |
| --- | --- | --- |
| **`headers`** | `Record<string, string>` (optional) | HTTP response headers. |
| **`cookies`** | `Cookie[]` (optional) | HTTP response cookies. |
| **`body`** | `any` (optional) | HTTP response body. |
| **`statusCode`** | `number` (optional) | HTTP response status code. If not set, defaults to `200`. |
| **`status`** | `number` (optional) | The same as `statusCode`. This property is ignored if `statusCode` is set. |

You can also modify the `context.res` object without overwriting it. The default `context.res` object uses the `HttpResponseFull` interface, which supports the following methods in addition to the `HttpResponseSimple` properties:

| Method | Description |
| --- | --- |
| **`status()`** | Sets the status. |
| **`setHeader()`** | Sets a header field. **NOTE:** `res.set()` and `res.header()` are also supported and do the same thing. |
| **`getHeader()`** | Gets a header field. **NOTE:** `res.get()` is also supported and does the same thing. |
| **`removeHeader()`** | Removes a header. |
| **`type()`** | Sets the "content-type" header. |
| **`send()`** | This method is deprecated. It sets the body and calls `context.done()` to indicate a sync function is finished. **NOTE:** `res.end()` is also supported and does the same thing. |
| **`sendStatus()`** | This method is deprecated. It sets the status code and calls `context.done()` to indicate a sync function is finished. |
| **`json()`** | This method is deprecated. It sets the "content-type" to "application/json", sets the body, and calls `context.done()` to indicate a sync function is finished. |

You can set the response in several ways. For example, you can use:

- **A simple interface with type `HttpResponseInit`:** This option is the most concise way of returning responses.

  #### [JavaScript](#tab/javascript)

  ```javascript
  return { body: `Hello, world!` };
  ```

  #### [TypeScript](#tab/typescript)

  ```typescript
  return { body: `Hello, world!` };
  ```

  ***

  The `HttpResponseInit` interface has the following properties:

  | Property | Type | Description |
  | --- | --- | --- |
  | **`body`** | `BodyInit` (optional) | HTTP response body as one of [`ArrayBuffer`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/ArrayBuffer), [`AsyncIterable<Uint8Array>`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Uint8Array), [`Blob`](https://developer.mozilla.org/docs/Web/API/Blob), [`FormData`](https://developer.mozilla.org/docs/Web/API/FormData), [`Iterable<Uint8Array>`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Uint8Array), [`NodeJS.ArrayBufferView`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/ArrayBuffer), [`URLSearchParams`](https://developer.mozilla.org/docs/Web/API/URLSearchParams), `null`, or `string`. |
  | **`jsonBody`** | `any` (optional) | A JSON-serializable HTTP Response body. If set, the `HttpResponseInit.body` property is ignored in favor of this property. |
  | **`status`** | `number` (optional) | HTTP response status code. If not set, defaults to `200`. |
  | **`headers`** | [`HeadersInit`](https://developer.mozilla.org/docs/Web/API/Headers) (optional) | HTTP response headers. |
  | **`cookies`** | `Cookie[]` (optional) | HTTP response cookies. |

- **As a class with type `HttpResponse`:** This option provides helper methods for reading and modifying various parts of the response like the headers.

  #### [JavaScript](#tab/javascript)

  ```javascript
  const response = new HttpResponse({ body: `Hello, world!` });
  response.headers.set("content-type", "application/json");
  return response;
  ```

  #### [TypeScript](#tab/typescript)

  ```typescript
  const response = new HttpResponse({ body: `Hello, world!` });
  response.headers.set("content-type", "application/json");
  return response;
  ```

  ***

  The `HttpResponse` class accepts an optional `HttpResponseInit` as an argument to its constructor and has the following properties:

  | Property       | Type                                                            | Description                                                       |
  | -------------- | --------------------------------------------------------------- | ----------------------------------------------------------------- | -------------------------- |
  | **`status`**   | `number`                                                        | HTTP response status code.                                        |
  | **`headers`**  | [`Headers`](https://developer.mozilla.org/docs/Web/API/Headers) | HTTP response headers.                                            |
  | **`cookies`**  | `Cookie[]`                                                      | HTTP response cookies.                                            |
  | **`body`**     | [`ReadableStream                                                | null`](https://developer.mozilla.org/docs/Web/API/ReadableStream) | Body as a readable stream. |
  | **`bodyUsed`** | `boolean`                                                       | A boolean indicating if the body is already read.      |
