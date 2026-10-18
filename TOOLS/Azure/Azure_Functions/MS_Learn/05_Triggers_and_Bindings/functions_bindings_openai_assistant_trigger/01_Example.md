---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_openai_assistant_trigger/01_Example"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-openai-assistant-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure OpenAI assistant trigger for Azure Functions - Example

[← overview](<_index.md>) · [Connections →](<02_Connections.md>) · section 1/2 of [Azure OpenAI assistant trigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Learn how to use the Azure OpenAI assistant trigger to execute code based on custom chat bots and skills in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-openai-assistant-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-openai-assistant-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Go support isn't currently available for this binding.

This example demonstrates how to create an assistant that adds a new todo task to a database. The trigger has a static description of `Create a new todo task` used by the model. The function itself takes a string, which represents a new task to add. When executed, the function adds the task as a new todo item in a custom item store and returns a response from the store.

This example demonstrates how to create an assistant that adds a new todo task to a database. The trigger has a static description of `Create a new todo task` used by the model. The function itself takes a string, which represents a new task to add. When executed, the function adds the task as a new todo item in a custom item store and returns a response from the store. 

This example demonstrates how to create an assistant that adds a new todo task to a database. The trigger has a static description of `Create a new todo task` used by the model. The function itself takes a string, which represents a new task to add. When executed, the function adds the task as a new todo item in a custom item store and returns a response from the store. 

This example demonstrates how to create an assistant that adds a new todo task to a database. The trigger has a static description of `Create a new todo task` used by the model. The function itself takes a string, which represents a new task to add. When executed, the function adds the task as a new todo item in a custom item store and returns a response from the store. 

Here's the _function.json_ file for Add Todo:

For more information about *function.json* file properties, see the [Configuration](#configuration) section.

This example demonstrates how to create an assistant that adds a new todo task to a database. The trigger has a static description of `Create a new todo task` used by the model. The function itself takes a string, which represents a new task to add. When executed, the function adds the task as a new todo item in a custom item store and returns a response from the store.

## Attributes

Apply the `AssistantSkillTrigger` attribute to define an assistant trigger, which supports these parameters:

| Parameter | Description |
| --------- | ----------- |
| **FunctionDescription** | Gets the description of the assistant function, which is provided to the model. |
| **FunctionName** | _Optional_. Gets or sets the name of the function called by the assistant.|
| **ParameterDescriptionJson** | _Optional_. Gets or sets a JSON description of the function parameter, which is provided to the model. For more information, see [Usage](#usage).|

## Annotations

The `AssistantSkillTrigger` annotation enables you to define an assistant trigger, which supports these parameters: 

| Element | Description |
| ------- | ----------- |
| **name** | Gets or sets the name of the input binding. |
| **functionDescription** | Gets the description of the assistant function, which is provided to the model. |
| **functionName** | _Optional_. Gets or sets the name of the function called by the assistant.|
| **parameterDescriptionJson** | _Optional_. Gets or sets a JSON description of the function parameter, which is provided to the model. For more information, see [Usage](#usage).|

## Decorators

During the preview, define the input binding as a `generic_trigger` binding of type `assistantSkillTrigger`, which supports these parameters:

|Parameter | Description |
|---------|-------------|
| **function_description** | Gets the description of the assistant function, which is provided to the model. |
| **function_name** | _Optional_. Gets or sets the name of a function called by the assistant.|
| **parameterDescriptionJson** | _Optional_. Gets or sets a JSON description of the function parameter, which is provided to the model. For more information, see [Usage](#usage).|

## Configuration

The binding supports these configuration properties that you set in the function.json file.

|Property | Description |
|-----------------------|-------------|
| **type** | Must be `AssistantSkillTrigger`. |
| **direction** | Must be `in`. |
| **name** | The name of the trigger. |
| **functionName** | Gets or sets the name of the function called by the assistant.|
| **functionDescription** | Gets the description of the assistant function, which is provided to the language model. |
| **parameterDescriptionJson** | _Optional_. Gets or sets a JSON description of the function parameter, which is provided to the model. For more information, see [Usage](#usage).|

## Configuration

The binding supports these properties, which are defined in your code: 

|Property | Description |
|-----------------------|-------------|
| **type** | Must be `AssistantSkillTrigger`. |
| **name** | The name of the trigger. |
| **functionName** | Gets or sets the name of the function called by the assistant.|
| **functionDescription** | Gets the description of the assistant function, which is provided to the LLM|
| **parameterDescriptionJson** | _Optional_. Gets or sets a JSON description of the function parameter, which is provided to the model. For more information, see [Usage](#usage).|

See the [Example section](#example) for complete examples.

## Usage

When `parameterDescriptionJson` JSON value isn't provided, it's autogenerated. For more information on the syntax of this object, see the [OpenAI function calling documentation](https://developers.openai.com/api/docs/guides/function-calling#defining-functions).
