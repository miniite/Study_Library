---
id: "TOOLS/Databricks/MS_Learn/23_Developers/manual_bundle/03_Step_3_Add_a_bundle_configuration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/manual-bundle"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a bundle manually - Step 3: Add a bundle configuration schema file to the project

[← Step 2: Add notebooks to the project](<02_Step_2_Add_notebooks_to_the_projec.md>) · [Step 4: Add a bundle configuration file to the project →](<04_Step_4_Add_a_bundle_configuration.md>) · section 3/6 of [Create a bundle manually](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Create a bundle from scratch.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/manual-bundle](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/manual-bundle); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you are using an IDE such as Visual Studio Code, PyCharm Professional, or IntelliJ IDEA Ultimate that supports YAML files and JSON schema files, you can use your IDE to not only create the bundle configuration schema file but to check your project's bundle configuration file syntax and formatting.

### Visual Studio Code

1. Add YAML language server support to Visual Studio Code, for example by installing the [YAML](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml) extension from the Visual Studio Code Marketplace.
2. Generate the bundle configuration JSON schema file by using the Databricks CLI to run the `bundle schema` command and redirect the output to a JSON file. For example, generate a file named `bundle_config_schema.json` in the current directory, as follows:

   ```bash
   databricks bundle schema > bundle_config_schema.json
   ```
3. In Step 4 you will add the following comment to the beginning of your bundle configuration file, which associates your bundle configuration file with the specified JSON schema file:

   ```yaml
   # yaml-language-server: $schema=bundle_config_schema.json
   ```

   Note

   In the preceding comment, if your bundle configuration JSON schema file is in a different path, replace `bundle_config_schema.json` with the full path to your schema file.

### PyCharm Professional

1. Generate the bundle configuration JSON schema file using the Databricks CLI to run the `bundle schema` command and redirect the output to a JSON file. For example, generate a file named `bundle_config_schema.json` in the current directory, as follows:

   ```bash
   databricks bundle schema > bundle_config_schema.json
   ```
2. Configure PyCharm to recognize the bundle configuration JSON schema file, and then complete the JSON schema mapping, by following the instructions in [Configure a custom JSON schema](https://www.jetbrains.com/help/pycharm/json.html#ws_json_schema_add_custom_procedure).
3. In Step 4 you will use PyCharm to create or open a bundle configuration file. By convention, this file is named `databricks.yml`.

### IntelliJ IDEA Ultimate

1. Generate the bundle configuration JSON schema file by using the Databricks CLI to run the `bundle schema` command and redirect the output to a JSON file. For example, generate a file named `bundle_config_schema.json` in the current directory, as follows:

   ```bash
   databricks bundle schema > bundle_config_schema.json
   ```
2. Configure IntelliJ IDEA to recognize the bundle configuration JSON schema file, and then complete the JSON schema mapping, by following the instructions in [Configure a custom JSON schema](https://www.jetbrains.com/help/idea/json.html#ws_json_schema_add_custom_procedure).
3. In Step 4 you will use IntelliJ IDEA to create or open a bundle configuration file. By convention, this file is named `databricks.yml`.
