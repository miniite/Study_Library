---
id: "TOOLS/Databricks/MS_Learn/23_Developers/templates/05_Custom_bundle_templates_Template_s"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/templates"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles project templates - Custom bundle templates - Template schema

[← Custom bundle templates - Template project structure](<04_Custom_bundle_templates_Template_p.md>) · [Custom bundle templates - Configuration templates →](<06_Custom_bundle_templates_Configurat.md>) · section 5/10 of [Declarative Automation Bundles project templates](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/10)** - Learn about the syntax and commands for creating and using bundle templates. Bundles enable programmatic management of Databricks workflows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/templates](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/templates); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A custom bundle template project must contain a `databricks_template_schema.json` [JSON file](https://json-schema.org/specification.html) at the project root. This file defines fields used by the Databricks CLI when the `bundle init` command is run, such as prompt text.

The following basic `databricks_template_schema.json` file defines an input variable `project_name` for the bundle project, which includes the prompt message and a default value. It then defines a success message for bundle project initialization that uses the input variable value within the message.

```json
{
  "properties": {
    "project_name": {
      "type": "string",
      "default": "basic_bundle",
      "description": "What is the name of the bundle you want to create?",
      "order": 1
    }
  },
  "success_message": "\nYour bundle '{{.project_name}}' has been created."
}
```

#### Template schema fields

The `databricks_template_schema.json` file supports defining input variables for collecting information during bundle initialization from your user within the `properties` field, as well as additional fields to customize the initialization.

Input variables are defined in the `properties` field of the template schema. Each input variable defines metadata needed to present a prompt to the user during bundle initalization. The value of the variable is then accessible using template variable syntax, such as `{{.project_name}}`.

You can also set the values of some fields to customize the bundle initialization process.

Supported schema fields are listed in the following table.

| Schema field | Description |
| --- | --- |
| `properties` | The bundle template input variable definitions. Databricks recommends defining at least one input variable that is the name of the bundle project. |
| `properties.<variable_name>` | The name of the input variable. |
| `properties.<variable_name>.default` | A default value to use if a value is not provided by the user with `--config-file` as part of the `bundle init` command, or at the command line when they are prompted for it. |
| `properties.<variable_name>.description` | The user prompt message associated with the input variable. |
| `properties.<variable_name>.enum` | A list of possible values for the property, such as `"enum": ["azure", "aws", "gcp"]`. If this field is defined, the Databricks CLI presents the values in a list at the command line to prompt the user to select a value. |
| `properties.<variable_name>.order` | An integer that defines the relative order for the input properties. This controls the order in which the prompts for these input variables are shown at the command line. |
| `properties.<variable_name>.pattern` | The regexp pattern to use to validate the user input, for example `"pattern": "^[^ .\\\\/]{3,}$"`. For supported regexp syntax, see <https://github.com/google/re2/wiki/Syntax>. |
| `properties.<variable_name>.pattern_match_failure_message` | The message that is displayed to the user if the value entered by the user does not match the pattern specified, for example, `Project name must be at least 3 characters long and cannot contain the following characters: \"\\\", \"/\", \" \" and \".\"."`. |
| `properties.<variable_name>.skip_prompt_if` | Skip prompting for the input variable if this schema is satisfied by the configuration already present. In that case the default value of the property is used instead. For an example, see the [mlops-stacks template](https://github.com/databricks/mlops-stacks/blob/main/databricks_template_schema.json). Only `const` comparisons are supported. |
| `properties.<variable_name>.skip_prompt_if.properties.<previous_variable_name>.const` | If the value for `<previous_variable_name>` matches the constant configured in `skip_prompt_if`, then the prompt for `<variable_name>` will be skipped. |
| `template_dir` | The path to the template directory, such as `../default`. This enables generic templates by allowing multiple `databricks_template_schema.json` files to reference the same directory. |
| `welcome_message` | The first message to output before prompting the user for input. |
| `success_message` | The message to print after the template is successfully initialized. |
| `min_databricks_cli_version` | The minimum semver version of this Databricks CLI that the template requires. `databricks bundle init` fails if the CLI version is less than this version. |
| `version` | Reserved for future use. The version of the schema. This is used to determine if the schema is compatible with the current CLI version. |
