---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/node_scale_performance/02_Improving_throughput_performance"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/node-scale-performance"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimize performance and scaling for Node.js Azure Functions - Improving throughput performance

[← Horizontal scaling](<01_Horizontal_scaling.md>) · [Monitoring and profiling →](<03_Monitoring_and_profiling.md>) · section 2/3 of [Optimize performance and scaling for Node.js Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to optimize Node.js Azure Functions for high throughput, efficient scaling, and low latency under load.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/node-scale-performance](https://learn.microsoft.com/en-us/azure/azure-functions/node-scale-performance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The default configurations are suitable for most Azure Functions applications. However, you can improve the performance of your applications' throughput by employing configurations based on your workload profile. The first step is to understand the type of workload that you're running.

| Workload type | Function app characteristics | Examples |
| --- | --- | --- |
| **I/O-bound** | • App needs to handle many concurrent invocations.<br>• App processes a large number of I/O events, such as network calls and disk read/writes. | • Web APIs<br>• Database operations<br>• File processing |
| **CPU-bound** | • App does long-running computations, such as image processing.<br>• App does data transformation or complex calculations. | • Data processing<br>• Content transformation<br>• Algorithm execution |

As real-world function workloads are usually a mix of I/O and CPU bound, profile the app under realistic production loads. The following sections cover specific optimizations:

* [Async/await patterns](#asyncawait-patterns)
* [Multiple language worker processes](#use-multiple-language-worker-processes)  
* [Event loop optimization](#event-loop-optimization)
* [Memory management](#memory-management)
* [Code optimization](#code-optimization)

### Async/await patterns

Node.js is built on an event-driven, non-blocking I/O model that makes it lightweight and efficient for I/O-bound operations. For applications that process a large number of I/O events or are I/O bound, you can improve performance significantly by using proper async/await patterns:

- **Use `Promise.all()` for parallel operations**: When you have multiple independent async operations, run them in parallel rather than sequentially.
- **Avoid blocking the event loop**: Don't use synchronous operations in async functions.
- **Use streaming for large data**: Process large datasets using streams rather than loading everything into memory.
- **Implement proper error handling**: Use try/catch blocks and handle Promise rejections.

The following example demonstrates parallel async operations with `Promise.all()`:

**JavaScript**

```javascript
const { app } = require('@azure/functions');

app.http('optimizedHttpTrigger', {
    methods: ['GET', 'POST'],
    handler: async (request, context) => {
        // Good: Using async/await for HTTP calls
        const response = await fetch('https://api.example.com/data');
        const data = await response.json();
        
        // Good: Parallel async operations
        const [user, orders] = await Promise.all([
            fetchUser(data.userId),
            fetchOrders(data.userId)
        ]);
        
        return { 
            jsonBody: { user, orders }
        };
    }
});

async function fetchUser(userId) {
    const response = await fetch(`https://api.example.com/users/${userId}`);
    return await response.json();
}

async function fetchOrders(userId) {
    const response = await fetch(`https://api.example.com/orders?userId=${userId}`);
    return await response.json();
}
```

**TypeScript**

```typescript
import { app, HttpRequest, HttpResponseInit, InvocationContext } from '@azure/functions';

interface User {
    id: string;
    name: string;
    email: string;
}

interface Order {
    id: string;
    userId: string;
    amount: number;
}

async function optimizedHttpTrigger(request: HttpRequest, context: InvocationContext): Promise<HttpResponseInit> {
    // Good: Using async/await for HTTP calls
    const response = await fetch('https://api.example.com/data');
    const data = await response.json();
    
    // Good: Parallel async operations
    const [user, orders] = await Promise.all([
        fetchUser(data.userId),
        fetchOrders(data.userId)
    ]);
    
    return { 
        jsonBody: { user, orders }
    };
}

async function fetchUser(userId: string): Promise<User> {
    const response = await fetch(`https://api.example.com/users/${userId}`);
    return await response.json();
}

async function fetchOrders(userId: string): Promise<Order[]> {
    const response = await fetch(`https://api.example.com/orders?userId=${userId}`);
    return await response.json();
}

app.http('optimizedHttpTrigger', {
    methods: ['GET', 'POST'],
    handler: optimizedHttpTrigger
});
```

---

**JavaScript**

```javascript
module.exports = async function (context, req) {
    // Good: Using async/await for HTTP calls
    const response = await fetch('https://api.example.com/data');
    const data = await response.json();
    
    // Good: Parallel async operations
    const [user, orders] = await Promise.all([
        fetchUser(data.userId),
        fetchOrders(data.userId)
    ]);
    
    context.res = {
        body: { user, orders }
    };
};

async function fetchUser(userId) {
    const response = await fetch(`https://api.example.com/users/${userId}`);
    return await response.json();
}

async function fetchOrders(userId) {
    const response = await fetch(`https://api.example.com/orders?userId=${userId}`);
    return await response.json();
}
```

**TypeScript**

```typescript
import { AzureFunction, Context, HttpRequest } from "@azure/functions";

interface User {
    id: string;
    name: string;
    email: string;
}

interface Order {
    id: string;
    userId: string;
    amount: number;
}

const httpTrigger: AzureFunction = async function (context: Context, req: HttpRequest): Promise<void> {
    // Good: Using async/await for HTTP calls
    const response = await fetch('https://api.example.com/data');
    const data = await response.json();
    
    // Good: Parallel async operations
    const [user, orders] = await Promise.all([
        fetchUser(data.userId),
        fetchOrders(data.userId)
    ]);
    
    context.res = {
        body: { user, orders }
    };
};

async function fetchUser(userId: string): Promise<User> {
    const response = await fetch(`https://api.example.com/users/${userId}`);
    return await response.json();
}

async function fetchOrders(userId: string): Promise<Order[]> {
    const response = await fetch(`https://api.example.com/orders?userId=${userId}`);
    return await response.json();
}

export default httpTrigger;
```

---

### Use multiple language worker processes

By default, every Functions host instance has a single language worker process. You can increase the number of worker processes per host (up to 10) by using the [`FUNCTIONS_WORKER_PROCESS_COUNT`](<../../11_Reference/functions_app_settings/_index.md>) application setting. Azure Functions then tries to evenly distribute simultaneous function invocations across these workers.

> **Warning**
> Use the `FUNCTIONS_WORKER_PROCESS_COUNT` setting with caution. Multiple processes running in the same instance can lead to unpredictable behavior and increase function load times. If you use this setting, [running from a package file](<../../08_Deployment_and_Integration/deployment_zip_push/07_Run_functions_from_the_deployment.md#run-functions-from-the-deployment-package>) can offset these downsides.

For CPU-bound apps, set the number of language workers to be the same as or higher than the number of cores that are available per function app. To learn more, see [Available instance SKUs](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/04_Premium_plan_settings.md#available-instance-skus>).

I/O-bound apps might also benefit from increasing the number of worker processes beyond the number of cores available. Keep in mind that setting the number of workers too high can affect overall performance due to the increased number of required context switches.

### Event loop optimization

Node.js uses a single-threaded event loop to handle I/O operations. Optimizing how your code interacts with the event loop is crucial for performance.

#### Keep the event loop free

Synchronous loops that perform heavy computation block the event loop and prevent other invocations from being processed. Instead, break large datasets into batches and yield control between batches with `setImmediate`:

```typescript
async function processDataNonBlocking(data: any[]) {
    const batchSize = 100;
    
    for (let i = 0; i < data.length; i += batchSize) {
        const batch = data.slice(i, i + batchSize);
        
        await Promise.all(
            batch.map(item => processItem(item))
        );
        
        // Allow event loop to process other tasks
        await new Promise(resolve => setImmediate(resolve));
    }
}
```

#### Monitor event loop delay

Use the following pattern to measure how long tasks wait in the event loop queue:

```typescript
import { performance } from 'perf_hooks';

function measureEventLoopDelay(context: any) {
    const start = performance.now();
    setImmediate(() => {
        const delay = performance.now() - start;
        context.log(`Event loop delay: ${delay}ms`);
    });
}
```

### Memory management

Efficient memory usage is critical for Azure Functions performance, especially regarding cold starts and scaling. Follow these general guidelines when optimizing your memory usage:

+ **Minimize global variables**: Heavy objects in global scope affect cold start times.
+ **Use connection pooling**: Reuse database connections and HTTP clients.
+ **Clean up resources**: Properly close connections and clear timers.

```typescript
import { app, InvocationContext, Timer } from '@azure/functions';

// Good: Connection pooling
class DatabaseManager {
    private static instance: DatabaseManager;
    private connectionPool: any;
    
    private constructor() {
        this.connectionPool = createConnectionPool({
            max: 10,
            min: 2,
            idleTimeoutMillis: 30000
        });
    }
    
    public static getInstance(): DatabaseManager {
        if (!DatabaseManager.instance) {
            DatabaseManager.instance = new DatabaseManager();
        }
        return DatabaseManager.instance;
    }
    
    public async query(sql: string): Promise<any> {
        const client = await this.connectionPool.connect();
        try {
            return await client.query(sql);
        } finally {
            client.release();
        }
    }
}

async function timerTrigger(myTimer: Timer, context: InvocationContext): Promise<void> {
    const db = DatabaseManager.getInstance();
    const results = await db.query('SELECT * FROM users');
    
    context.log(`Processed ${results.length} users`);
}

app.timer('timerTrigger', {
    schedule: '0 */5 * * * *',
    handler: timerTrigger
});
```

### Code optimization

You can further optimize your code by bundling your app, using a lazy loading strategy, and optimizing your data structures.

#### Bundle your dependencies

Use bundling tools like esbuild, webpack, or rollup to combine your function app into fewer files. Bundling reduces the number of files the runtime loads during cold start, which directly improves startup time, especially for apps with large dependency trees. For more information, see [Bundle before deployment](<../typescript_build_options/04_Custom_dependencies.md#bundle-before-deployment>).

#### Minimize module loading time

Loading heavy modules at the global scope increases cold start time because every import runs before the first invocation. Use dynamic imports to defer loading until the module is actually needed:

```typescript
async function processData(data: any) {
    const { heavyFunction } = await import('heavy-library');
    return heavyFunction(data);
}
```

#### Use efficient data structures

When you need to look up items frequently, use a `Map` instead of `Array.find()`. A `Map` provides O(1) lookups compared to O(n) for array scanning:

```typescript
const userMap = new Map();
const users = await fetchUsers();
users.forEach(user => userMap.set(user.id, user));

const user = userMap.get(userId); // O(1) lookup
```
