---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_mcp_apps/05_Review_the_code_optional"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-mcp-apps"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Build MCP Apps using Azure Functions - Review the code (optional)

[← Verify by using GitHub Copilot](<04_Verify_by_using_GitHub_Copilot.md>) · [Deploy to Azure →](<06_Deploy_to_Azure.md>) · section 5/6 of [Quickstart: Build MCP Apps using Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to create and deploy an MCP App that returns interactive UI using Azure Functions. This quickstart uses the Azure Developer CLI to deploy an MCP App project that enables AI clients to access tools with rich interactive interfaces hosted on Azure's Flex Consumption plan.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-mcp-apps](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-mcp-apps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can review the code that defines the MCP Apps tools. An MCP Apps tool requires two components:

+ A **tool with UI metadata** that declares a `ui.resourceUri` pointing to a UI resource.
+ A **resource** that serves the bundled HTML/JavaScript at the matching `ui://` URI.
The function code for the MCP Apps weather tool is defined in the `src/functions/weatherMcpApp.js` file. In this function, the `metadata` property on `app.mcpTool()` adds UI metadata to the `getWeather` tool when it's registered.

The `getWeather` handler fetches weather data for a location and returns it as JSON.

The `app.mcpResource()` function registers the `getWeatherWidget` handler, which serves the HTML widget.

The `getWeatherWidget` handler reads and returns the bundled HTML file.

The `TOOL_METADATA` constant declares a `ui.resourceUri` that tells the MCP host to fetch the interactive UI from `ui://weather/index.html` after the tool runs.

You can view the complete project template in the [Azure Functions JavaScript MCP Server](https://github.com/Azure-Samples/remote-mcp-functions-javascript) GitHub repository.
The function code for the MCP Apps weather tool is defined in the `src/McpWeatherApp` folder. In this function, the `[McpMetadata]` attribute adds UI metadata to the `GetWeather` tool.

The `[McpResourceTrigger]` attribute is applied to the `GetWeatherWidget` function, which serves the HTML widget.

The `ToolMetadata` constant declares a `ui.resourceUri` that tells the MCP host to fetch the interactive UI from `ui://weather/index.html` after the tool runs.

The `GetWeatherWidget` function serves the bundled HTML file at that URI using `[McpResourceTrigger]`.

You can view the complete project template in the [Azure Functions .NET MCP Server](https://github.com/Azure-Samples/remote-mcp-functions-dotnet/tree/main/src/McpWeatherApp) GitHub repository.
The function code for the MCP Apps weather tool is defined in the `src/McpWeatherApp/function_app.py` file. In this function, the `metadata` parameter on `@app.mcp_tool()` adds UI metadata to the `get_weather` tool.

The `@app.mcp_resource_trigger()` decorator is applied to the `get_weather_widget` function, which serves the HTML widget.

The `TOOL_METADATA` constant declares a `ui.resourceUri` that tells the MCP host to fetch the interactive UI from `ui://weather/index.html` after the tool runs.

The `get_weather_widget` function serves the bundled HTML file at that URI using `@app.mcp_resource_trigger()`.

You can view the complete project template in the [Azure Functions Python MCP Server](https://github.com/Azure-Samples/remote-mcp-functions-python/tree/main/src/McpWeatherApp) GitHub repository.
The function code for the MCP Apps weather tool is defined in the `mcp-weather-app/src/functions/weatherMcpApp.ts` file. In this function, the `metadata` property on `app.mcpTool()` adds UI metadata to the `getWeather` tool when it's registered.

The `getWeather` handler fetches weather data for a location and returns it as JSON.

The `app.mcpResource()` function registers the `getWeatherWidget` handler, which serves the HTML widget.

The `getWeatherWidget` handler reads and returns the bundled HTML file.

The `TOOL_METADATA` constant declares a `ui.resourceUri` that tells the MCP host to fetch the interactive UI from `ui://weather/index.html` after the tool runs.

You can view the complete project template in the [Azure Functions TypeScript MCP Server](https://github.com/Azure-Samples/remote-mcp-functions-typescript/tree/main/mcp-weather-app) GitHub repository.
The function code for the MCP Apps weather tool is defined in the `samples/McpWeatherApp` folder. In this function, the `@McpMetadata` annotation adds UI metadata to the `GetWeather` tool.

The `@McpResourceTrigger` annotation is applied to the `GetWeatherWidget` function, which serves the HTML widget.

The `TOOL_METADATA` constant declares a `ui.resourceUri` that tells the MCP host to fetch the interactive UI from `ui://weather/index.html` after the tool runs.

The `GetWeatherWidget` function serves the bundled HTML file at that URI using `@McpResourceTrigger`.

You can view the complete project template in the [Azure Functions Java MCP Server](https://github.com/Azure-Samples/remote-mcp-functions-java/tree/main/samples/McpWeatherApp) GitHub repository.
After verifying the MCP Apps tools locally, you can publish the project to Azure.
