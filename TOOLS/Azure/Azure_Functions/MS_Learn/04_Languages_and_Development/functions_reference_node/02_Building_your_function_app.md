---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_node/02_Building_your_function_app"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Node.js developer reference - Building your function app

[← Programming model](<01_Programming_model.md>) · [Running and debugging →](<03_Running_and_debugging.md>) · section 2/24 of [Azure Functions Node.js developer reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/24)** - Develop Azure Functions using JavaScript and TypeScript with the @azure/functions npm package, including programming models, triggers, bindings, and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section covers the essential components for creating and structuring your Node function app, including the [`@azure/functions` library](#the-azurefunctions-library), [project structure](#folder-structure), and [package management](#package-management).

### The `@azure/functions` library

The `@azure/functions` TypeScript/JavaScript library provides the core types and functions you use to interact with the Azure Functions runtime. To see all types and methods available, visit the [`@azure/functions` API](https://learn.microsoft.com/en-us/javascript/api/%40azure/functions/).

Your function code can use `@azure/functions` to:
- Register functions and define triggers (v4 model).
- Access strongly-typed trigger input data (for example, `HttpRequest`, `Timer`).
- Create typed output values (such as `HttpResponseInit`).
- Interact with runtime-provided context and binding data.

If you're using `@azure/functions` in your app, include it in your project dependencies:

```json
{
  "dependencies": {
    "@azure/functions": "^4.0.0"
  }
}
```

> **Note**
> The `@azure/functions` library defines the programming surface for Node.js Azure Functions, but it isn't a general-purpose SDK. Use it specifically for authoring and running functions within the Azure Functions runtime.

### TypeScript configuration

For the best TypeScript development experience, ensure your `tsconfig.json` includes the proper configuration:

```json
{
  "compilerOptions": {
    "module": "commonjs",
    "target": "es6",
    "outDir": "dist",
    "rootDir": ".",
    "sourceMap": true,
    "strict": false,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  }
}
```

### Folder structure

**JavaScript**

A JavaScript project requires the folder structure shown in the following example:

```text
<project_root>/
 | - .vscode/
 | - node_modules/
 | - myFirstFunction/
 | | - index.js
 | | - function.json
 | - mySecondFunction/
 | | - index.js
 | | - function.json
 | - .funcignore
 | - host.json
 | - local.settings.json
 | - package.json
```

The main project folder, _<project_root>_, can contain the following files:

- **.vscode/**: (Optional) Contains the stored Visual Studio Code configuration. To learn more, see [Visual Studio Code settings](https://code.visualstudio.com/docs/getstarted/settings).
- **myFirstFunction/function.json**: Contains configuration for the function's trigger, inputs, and outputs. The name of the directory determines the name of your function.
- **myFirstFunction/index.js**: Stores your function code. To change this default file path, see [using scriptFile](#using-scriptfile).
- **.funcignore**: (Optional) Declares files that shouldn't get published to Azure. Usually, this file contains _.vscode/_ to ignore your editor setting, _test/_ to ignore test cases, and _local.settings.json_ to prevent local app settings from being published.
- **host.json**: Contains configuration options that affect all functions in a function app instance. This file gets published to Azure. Not all options are supported when running locally. To learn more, see [host.json](<../../11_Reference/functions_host_json/_index.md>).
- **local.settings.json**: Used to store app settings and connection strings when running locally. This file doesn't get published to Azure. To learn more, see [local.settings.file](<../functions_develop_local/03_Local_project_files.md#local-settings-file>).
- **package.json**: Contains configuration options like a list of package dependencies, the main entry point, and scripts.

**TypeScript**

A TypeScript project requires the following folder structure:

```text
<project_root>/
 | - .vscode/
 | - dist/
 | - node_modules/
 | - myFirstFunction/
 | | - index.ts
 | | - function.json
 | - mySecondFunction/
 | | - index.ts
 | | - function.json
 | - .funcignore
 | - host.json
 | - local.settings.json
 | - package.json
 | - tsconfig.json
```

The main project folder, _<project_root>_, can contain the following files:

- **.vscode/**: (Optional) Contains the stored Visual Studio Code configuration. To learn more, see [Visual Studio Code settings](https://code.visualstudio.com/docs/getstarted/settings).
- **dist/**: Contains the compiled JavaScript code after you run a build. You can configure the name of this folder in your "tsconfig.json" file. It should match the `scriptFile` property in your "function.json" files.
- **myFirstFunction/function.json**: Contains configuration for the function's trigger, inputs, and outputs. The name of the directory determines the name of your function. For TypeScript projects, this file must contain a `scriptFile` property pointing to your compiled JavaScript.
- **myFirstFunction/index.ts**: Stores your function code. To change this default file path, see [using scriptFile](#using-scriptfile).
- **.funcignore**: (Optional) Declares files that shouldn't get published to Azure. Usually, this file contains _.vscode/_ to ignore your editor setting, _test/_ to ignore test cases, and _local.settings.json_ to prevent local app settings from being published.
- **host.json**: Contains configuration options that affect all functions in a function app instance. This file gets published to Azure. Not all options are supported when running locally. To learn more, see [host.json](<../../11_Reference/functions_host_json/_index.md>).
- **local.settings.json**: Used to store app settings and connection strings when running locally. This file doesn't get published to Azure. To learn more, see [local.settings.file](<../functions_develop_local/03_Local_project_files.md#local-settings-file>).
- **package.json**: Contains configuration options like a list of package dependencies, the main entry point, and scripts.
- **tsconfig.json**: Contains TypeScript compiler options like the output directory.

---

**JavaScript**

A JavaScript project follows the recommended folder structure in the following example:

```text
<project_root>/
 | - .vscode/
 | - node_modules/
 | - src/
 | | - functions/
 | | | - myFirstFunction.js
 | | | - mySecondFunction.js
 | - test/
 | | - functions/
 | | | - myFirstFunction.test.js
 | | | - mySecondFunction.test.js
 | - .funcignore
 | - host.json
 | - local.settings.json
 | - package.json
```

The main project folder, _<project_root>_, can contain the following files:

- **.vscode/**: (Optional) Contains the stored Visual Studio Code configuration. To learn more, see [Visual Studio Code settings](https://code.visualstudio.com/docs/getstarted/settings).
- **src/functions/**: The default location for all functions and their related triggers and bindings.
- **test/**: (Optional) Contains the test cases of your function app.
- **.funcignore**: (Optional) Declares files that shouldn't get published to Azure. Usually, this file contains _.vscode/_ to ignore your editor setting, _test/_ to ignore test cases, and _local.settings.json_ to prevent local app settings from being published.
- **host.json**: Contains configuration options that affect all functions in a function app instance. This file gets published to Azure. Not all options are supported when running locally. To learn more, see [host.json](<../../11_Reference/functions_host_json/_index.md>).
- **local.settings.json**: Used to store app settings and connection strings when running locally. This file doesn't get published to Azure. To learn more, see [local.settings.file](<../functions_develop_local/03_Local_project_files.md#local-settings-file>).
- **package.json**: Contains configuration options like a list of package dependencies, the main entry point, and scripts.

**TypeScript**

A TypeScript project follows the recommended folder structure in the following example:

```text
<project_root>/
 | - .vscode/
 | - dist/
 | - node_modules/
 | - src/
 | | - functions/
 | | | - myFirstFunction.ts
 | | | - mySecondFunction.ts
 | - test/
 | | - functions/
 | | | - myFirstFunction.test.ts
 | | | - mySecondFunction.test.ts
 | - .funcignore
 | - host.json
 | - local.settings.json
 | - package.json
 | - tsconfig.json
```

The main project folder, _<project_root>_, can contain the following files:

- **.vscode/**: (Optional) Contains the stored Visual Studio Code configuration. To learn more, see [Visual Studio Code settings](https://code.visualstudio.com/docs/getstarted/settings).
- **dist/**: Contains the compiled JavaScript code after you run a build. You can configure the name of this folder in your "tsconfig.json" file.
- **src/functions/**: The default location for all functions and their related triggers and bindings.
- **test/**: (Optional) Contains the test cases of your function app.
- **.funcignore**: (Optional) Declares files that shouldn't get published to Azure. Usually, this file contains _.vscode/_ to ignore your editor setting, _test/_ to ignore test cases, and _local.settings.json_ to prevent local app settings from being published.
- **host.json**: Contains configuration options that affect all functions in a function app instance. This file gets published to Azure. Not all options are supported when running locally. To learn more, see [host.json](<../../11_Reference/functions_host_json/_index.md>).
- **local.settings.json**: Used to store app settings and connection strings when running locally. This file doesn't get published to Azure. To learn more, see [local.settings.file](<../functions_develop_local/03_Local_project_files.md#local-settings-file>).
- **package.json**: Contains configuration options like a list of package dependencies, the main entry point, and scripts.
- **tsconfig.json**: Contains TypeScript compiler options like the output directory.

---

### Package management

Effective package management is crucial for Node.js Azure Functions projects. This section covers dependency management, package configuration, and best practices for maintaining your function app dependencies.

#### Managing dependencies

All Node.js Azure Functions projects use npm for package management. Your `package.json` file defines the project configuration, dependencies, and scripts needed to build and run your functions.

**Essential package.json structure:**

```json
{
  "name": "my-functions-app",
  "version": "1.0.0",
  "description": "Azure Functions Node.js app",
  "main": "src/index.js",
  "scripts": {
    "build": "tsc",
    "watch": "tsc -w",
    "prestart": "npm run build",
    "start": "func start",
    "test": "jest"
  },
  "dependencies": {
    "@azure/functions": "^4.0.0"
  },
  "devDependencies": {
    "@azure/functions-core-tools": "^4.0.4670",
    "@types/node": "^18.0.0",
    "typescript": "^4.0.0",
    "jest": "^29.0.0"
  }
}
```

#### Runtime vs. development dependencies

Separate your dependencies appropriately:

**Runtime dependencies (`dependencies`):**
- `@azure/functions`: The core Azure Functions library
- Business logic libraries (lodash, axios, and similar packages)
- Database drivers (mongodb, mssql, and similar packages)
- Azure SDK packages (@azure/storage-blob, @azure/cosmos, and similar packages)

**Development dependencies (`devDependencies`):**
- TypeScript compiler and type definitions
- Testing frameworks (Jest, Mocha)
- Build tools and linters
- Azure Functions Core Tools (for local development)

#### TypeScript-specific packages

For TypeScript projects, include these essential development dependencies:

```json
{
  "devDependencies": {
    "@types/node": "^18.0.0",
    "typescript": "^4.0.0",
    "@typescript-eslint/eslint-plugin": "^5.0.0",
    "@typescript-eslint/parser": "^5.0.0"
  }
}
```

#### Security and updates

Regularly update your dependencies to address security vulnerabilities:

```bash
# Check for outdated packages
npm outdated

# Update packages
npm update

# Audit for security issues
npm audit
npm audit fix
```
