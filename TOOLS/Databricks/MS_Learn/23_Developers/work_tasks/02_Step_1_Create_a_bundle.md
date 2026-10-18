---
id: "TOOLS/Databricks/MS_Learn/23_Developers/work_tasks/02_Step_1_Create_a_bundle"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/work-tasks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Declarative Automation Bundles - Step 1: Create a bundle

[← Lifecycle of a bundle](<01_Lifecycle_of_a_bundle.md>) · [Step 2: Populate the bundle configuration files →](<03_Step_2_Populate_the_bundle_configu.md>) · section 2/6 of [Develop Declarative Automation Bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn about the steps for creating and managing Declarative Automation Bundles. Bundles enable programmatic management of Databricks workflows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/work-tasks](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/work-tasks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are three ways to begin creating a bundle:

1. Use the default bundle template.
2. Use a custom bundle template.
3. Create a bundle manually.

### Use a default bundle template

To use a Azure Databricks default bundle template to create a starter bundle that you can then customize further, use [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) version 0.218.0 or above to run the `bundle init` command, which allows you to choose from a list of available templates. See [databricks bundle init](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#init).

```bash
databricks bundle init
```

You can view the source for the default bundle templates in the [databricks/cli](https://github.com/databricks/cli/tree/main/libs/template/templates) and [databricks/mlops-stacks](https://github.com/databricks/mlops-stacks) GitHub public repositories.

Skip ahead to [Step 2: Populate the bundle configuration files](#step-2-populate-the-bundle-configuration-files).

### Use a custom bundle template

To use a bundle template other than the Azure Databricks default bundle template, you must know the local path or the URL to the remote bundle template location. Use [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) version 0.218.0 or above to run the `bundle init` command as follows:

```bash
databricks bundle init <project-template-local-path-or-url>
```

For more information about this command, see [Declarative Automation Bundles project templates](<../templates/_index.md>). For information about a specific bundle template, see the bundle template provider's documentation.

Skip ahead to [Step 2: Populate the bundle configuration files](#step-2-populate-the-bundle-configuration-files).

### Create a bundle manually

To create a bundle manually instead of by using a bundle template, create a project directory on your local machine, or an empty repository with a third-party Git provider.

In your directory or repository, create one or more bundle configuration files as input. These files are expressed in YAML format. There must be at minimum one (and only one) bundle configuration file named `databricks.yml`. Additional bundle configuration files must be referenced in the `include` mapping of the `databricks.yml` file.

To more easily and quickly create YAML files that conform to the bundle configuration syntax, you can use a tool such as [Visual Studio Code](https://code.visualstudio.com), [PyCharm Professional](https://www.jetbrains.com/pycharm/), or [IntelliJ IDEA Ultimate](https://www.jetbrains.com/idea/) that provide support for YAML files and JSON schema files, as follows:

#### Visual Studio Code

1. Add YAML language server support to Visual Studio Code, for example by installing the [YAML](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml) extension from the Visual Studio Code Marketplace.
2. Generate the bundle configuration JSON schema file using [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) version 0.218.0 or above to run the `bundle schema` [command](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#schema) and redirect the output to a JSON file. For example, generate a file named `bundle_config_schema.json` within the current directory, as follows:

   ```bash
   databricks bundle schema > bundle_config_schema.json
   ```
3. Use Visual Studio Code to create or open a bundle configuration file within the current directory. This file must be named `databricks.yml`.
4. Add the following comment to the beginning of your bundle configuration file:

   ```yaml
   # yaml-language-server: $schema=bundle_config_schema.json
   ```

   Note

   In the preceding comment, if your bundle configuration JSON schema file is in a different path, replace `bundle_config_schema.json` with the full path to your schema file.
5. Use the YAML language server features that you added earlier. For more information, see your YAML language server's documentation.

#### PyCharm Professional

1. Generate the bundle configuration JSON schema file by using [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) version 0.218.0 or above to run the `bundle schema` [command](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#schema) and redirect the output to a JSON file. For example, generate a file named `bundle_config_schema.json` within the current directory, as follows:

   ```bash
   databricks bundle schema > bundle_config_schema.json
   ```
2. Configure PyCharm to recognize the bundle configuration JSON schema file, and then complete the JSON schema mapping, by following the instructions in [Configure a custom JSON schema](https://www.jetbrains.com/help/pycharm/json.html#ws_json_schema_add_custom_procedure).
3. Use PyCharm to create or open a bundle configuration file. This file must be named `databricks.yml`. As you type, PyCharm checks for JSON schema syntax and formatting and provides code completion hints.

#### IntelliJ IDEA Ultimate

1. Generate the bundle configuration JSON schema file by using [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) version 0.218.0 or above to run the `bundle schema` [command](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#schema) and redirect the output to a JSON file. For example, generate a file named `bundle_config_schema.json` within the current directory, as follows:

   ```bash
   databricks bundle schema > bundle_config_schema.json
   ```
2. Configure IntelliJ IDEA to recognize the bundle configuration JSON schema file, and then complete the JSON schema mapping, by following the instructions in [Configure a custom JSON schema](https://www.jetbrains.com/help/idea/json.html#ws_json_schema_add_custom_procedure).
3. Use IntelliJ IDEA to create or open a bundle configuration file. This file must be named `databricks.yml`. As you type, IntelliJ IDEA checks for JSON schema syntax and formatting and provides code completion hints.
