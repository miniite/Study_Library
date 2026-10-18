---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/functions_node_upgrade_v4/05_Review_your_usage_of_context"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-node-upgrade-v4"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate to version 4 of the Node.js programming model for Azure Functions - Review your usage of context

[← Define your function in code](<04_Define_your_function_in_code.md>) · [Review your usage of HTTP types →](<06_Review_your_usage_of_HTTP_types.md>) · section 5/6 of [Migrate to version 4 of the Node.js programming model for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - This article shows you how to upgrade your existing function apps running on v3 of the Node.js programming model to v4.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-node-upgrade-v4](https://learn.microsoft.com/en-us/azure/azure-functions/functions-node-upgrade-v4); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In v4, the `context` object is simplified to reduce duplication and to make writing unit tests easier. For example, we streamlined the primary input and output so that they're accessed only as the argument and return value of your function handler.

You can't access the primary input and output on the `context` object anymore, but you must still access _secondary_ inputs and outputs on the `context` object. For more information about secondary inputs and outputs, see the [Node.js developer guide](<../../04_Languages_and_Development/functions_reference_node/_index.md>).

### Get the primary input as an argument

The primary input is also called the *trigger* and is the only required input or output. You must have one (and only one) trigger.

**v4**

Version 4 supports only one way of getting the trigger input, as the first argument:

*[variant: programming-language-javascript]*

```javascript
async function httpTrigger1(request, context) {
  const onlyOption = request;
```

*[variant: programming-language-typescript]*

```typescript
async function httpTrigger1(request: HttpRequest, context: InvocationContext): Promise<HttpResponseInit> {
  const onlyOption = request;
```

**v3**

Version 3 supports several ways of getting the trigger input:

*[variant: programming-language-javascript]*

```javascript
async function httpTrigger1(context, request) {
    const option1 = request;
    const option2 = context.req;
    const option3 = context.bindings.req;
```

*[variant: programming-language-typescript]*

```typescript
async function httpTrigger1(context: Context, req: HttpRequest): Promise<void> {
    const option1 = request;
    const option2 = context.req;
    const option3 = context.bindings.req;
```

---

> **Tip**
> Make sure you aren't using `context.req` or `context.bindings` to get the input.

### Set the primary output as your return value

**v4**

Version 4 supports only one way of setting the primary output, through the return value:

*[variant: programming-language-javascript]*

```javascript
return { 
  body: `Hello, ${name}!` 
};
```

*[variant: programming-language-typescript]*

```typescript
async function httpTrigger1(request: HttpRequest, context: InvocationContext): Promise<HttpResponseInit> {
    // ...
    return { 
      body: `Hello, ${name}!` 
    };
}
```

**v3**

Version 3 supports several ways of setting the primary output:

```javascript
// Option 1
context.res = {
    body: `Hello, ${name}!`
};
// Option 2, but you can't use this option with any async code:
context.done(null, {
    body: `Hello, ${name}!`
});
// Option 3, but you can't use this option with any async code:
context.res.send(`Hello, ${name}!`);
// Option 4, if "name" in function.json is "res":
context.bindings.res = {
    body: `Hello, ${name}!`
}
// Option 5, if "name" in function.json is "$return":
return {
    body: `Hello, ${name}!`
};
```

---

> **Tip**
> Make sure you always return the output in your function handler, instead of setting it with the `context` object.

### Context logging

In v4, logging methods were moved to the root `context` object as shown in the following example. For more information about logging, see the [Node.js developer guide](<../../04_Languages_and_Development/functions_reference_node/07_Logging.md#logging>).

**v4**

```javascript
context.log('This is an info log');
context.error('This is an error');
context.warn('This is an error');
```

**v3**

```javascript
context.log('This is an info log');
context.log.error('This is an error');
context.log.warn('This is an error');
```

---

### Create a test context

Version 3 doesn't support creating an invocation context outside the Azure Functions runtime, so authoring unit tests can be difficult. Version 4 allows you to create an instance of the invocation context, although the information during tests isn't detailed unless you add it yourself.

**v4**

```javascript
const testInvocationContext = new InvocationContext({
  functionName: 'testFunctionName',
  invocationId: 'testInvocationId'
});
```

**v3**

Not possible.

---
