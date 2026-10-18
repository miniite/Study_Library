---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/functions_node_upgrade_v4/06_Review_your_usage_of_HTTP_types"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-node-upgrade-v4"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate to version 4 of the Node.js programming model for Azure Functions - Review your usage of HTTP types

[← Review your usage of context](<05_Review_your_usage_of_context.md>) · [overview ↑](<_index.md>) · section 6/6 of [Migrate to version 4 of the Node.js programming model for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - This article shows you how to upgrade your existing function apps running on v3 of the Node.js programming model to v4.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-node-upgrade-v4](https://learn.microsoft.com/en-us/azure/azure-functions/functions-node-upgrade-v4); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The HTTP request and response types are now a subset of the [fetch standard](https://developer.mozilla.org/docs/Web/API/fetch). They're no longer unique to Azure Functions. 

The types use the [`undici`](https://undici.nodejs.org/) package in Node.js. This package follows the fetch standard and is [currently being integrated](https://github.com/nodejs/undici/issues/1737) into Node.js core.

### HttpRequest

**v4**

- *Body*. You can access the body by using a method specific to the type that you want to receive:

    ```javascript
    const body = await request.text();
    const body = await request.json();
    const body = await request.formData();
    const body = await request.arrayBuffer();
    const body = await request.blob();
    ```

- *Header*:

    ```javascript
    const header = request.headers.get('content-type');
    ```

- *Query parameter*:

    ```javascript
    const name = request.query.get('name');
    ```

**v3**

- *Body*. You can access the body in several ways, but the type returned isn't always consistent:

    ```javascript
    // returns a string, object, or Buffer
    const body = request.body;
    // returns a string
    const body = request.rawBody;
    // returns a Buffer
    const body = request.bufferBody;
    // returns an object representing a form
    const body = await request.parseFormBody();
    ```

- *Header*. You can retrieve a header in several ways:

    ```javascript
    const header = request.get('content-type');
    const header = request.headers.get('content-type');
    const header = context.bindingData.headers['content-type'];
    ```

- *Query parameter*:

    ```javascript
    const name = request.query.name;
    ```

---

### HttpResponse

**v4**

- *Status*:

    ```javascript
    return { status: 200 };
    ```

- *Body*:

    Use the `body` property to return most types like a `string` or `Buffer`:

    ```javascript
    return { body: "Hello, world!" };
    ```

    Use the `jsonBody` property for the easiest way to return a JSON response:

    ```javascript
    return { jsonBody: { hello: "world" } };
    ```

- *Header*. You can set the header in two ways, depending on whether you're using the `HttpResponse` class or the `HttpResponseInit` interface:

    ```javascript
    const response = new HttpResponse();
    response.headers.set('content-type', 'application/json');
    return response;
    ```

    ```javascript
    return {
      headers: { 'content-type': 'application/json' }
    };
    ```

**v3**

- *Status*. You can set a status in several ways:

    ```javascript
    context.res.status(200);
    context.res = { status: 200}
    context.res = { statusCode: 200 };
    return { status: 200};
    return { statusCode: 200 };
    ```

- *Body*. You can set a body in several ways and it's the same regardless of the body type (`string`, `Buffer`, JSON object, etc.):

    ```javascript
    context.res.send("Hello, world!");
    context.res.end("Hello, world!");
    context.res = { body: "Hello, world!" };
    return { body: "Hello, world!" };
    ```

- *Header*. You can set a header in several ways:

    ```javascript
    response.set('content-type', 'application/json');
    response.setHeader('content-type', 'application/json');
    response.headers = { 'content-type': 'application/json' }
    context.res = {
      headers: { 'content-type': 'application/json' }
    };
    return {
      headers: { 'content-type': 'application/json' }
    };
    ```

---

*[variant: programming-language-javascript]*

> **Tip**
> Update any logic by using the HTTP request or response types to match the new methods.

*[variant: programming-language-typescript]*

> **Tip**
> Update any logic by using the HTTP request or response types to match the new methods. You should get TypeScript build errors to help you identify if you're using old methods.

## Troubleshoot

See the [Node.js Troubleshoot guide](<../../04_Languages_and_Development/functions_node_troubleshoot.md>).
