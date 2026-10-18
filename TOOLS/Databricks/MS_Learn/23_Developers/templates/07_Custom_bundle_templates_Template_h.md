---
id: "TOOLS/Databricks/MS_Learn/23_Developers/templates/07_Custom_bundle_templates_Template_h"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/templates"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles project templates - Custom bundle templates - Template helpers and variables

[← Custom bundle templates - Configuration templates](<06_Custom_bundle_templates_Configurat.md>) · [Custom bundle templates - Test the bundle template →](<08_Custom_bundle_templates_Test_the_b.md>) · section 7/10 of [Declarative Automation Bundles project templates](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/10)** - Learn about the syntax and commands for creating and using bundle templates. Bundles enable programmatic management of Databricks workflows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/templates](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/templates); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Template helpers are functions provided by Databricks that you can use within your template files to get user-specific information at runtime or interact with the template engine. You can also define your own template variables.

The following template helpers are available for Databricks bundle template projects. For information about using Go templates and variables, see [Go templates](https://pkg.go.dev/text/template).

| Helper | Description |
| --- | --- |
| `{{url}}` | An alias for <https://pkg.go.dev/net/url#Parse>. This allows usage of all methods of `url.URL`. |
| `{{regexp}}` | An alias for <https://pkg.go.dev/regexp#Compile>. This allows usage of all methods of `regexp.Regexp`. |
| `{{random_int}}` | Returns, as an int, a non-negative pseudo-random number in the half-open interval (0,n). |
| `{{uuid}}` | Returns, as a string, a UUID which is a 128 bit (16 byte) Universal Unique IDentifier as defined in RFC 4122.This ID is stable for the duration of the template execution, and can be used to populate the `bundle.uuid` field in databricks.yml by template authors. |
| `{{bundle_uuid}}` | A unique ID for the bundle. Multiple invocations of this function will return the same UUID. |
| `{{pair}}` | A key value pair. This is used with the `map` helper to generate maps to use inside a template. |
| `{{map}}` | Converts a list of pairs to a map object. This is useful to pass multiple objects to templates defined in the library directory. Because Go text template syntax for invoking a template only allows specifying a single argument, this function can be used to workaround that limitation. For example in the following line, `{{template "my_template" (map (pair "foo" $arg1) (pair "bar" $arg2))}}`, `$arg1` and `$arg2` can be referred to from inside `my_template` as `.foo` and `.bar`. |
| `{{smallest_node_type}}` | Returns the smallest node type. |
| `{{path_separator}}` | The path separator character for the operating system. This is `/` for Unix-based systems and `\` for Windows. |
| `{{workspace_host}}` | The workspace host URL the user is currently authenticated to. |
| `{{user_name}}` | The full name of the user initializing the template. |
| `{{short_name}}` | The short name of the user initializing the template. |
| `{{default_catalog}}` | Returns the default workspace catalog. If there is no default, or if Unity Catalog is not enabled, this returns an empty string. |
| `{{is_service_principal}}` | Whether or not the current user is a service principal. |
| `{{ skip <glob-pattern-relative-to-current-directory> }}` | Causes the template engine to skip generating all files and directories that match the input glob pattern. For an example, see the [mlops-stacks template](https://github.com/databricks/mlops-stacks/blob/13a10ebf6a3fbb90c93efad7bce833811052b58e/template/update_layout.tmpl#L6). |

#### Custom template helpers

To define your own template helpers, create a template file in the `library` folder of the template project and use Go templating syntax to define helpers. For example, the following contents of a `library/variables.tmpl` file define the variables `cli_version` and `model_name`. When this template is used to initialize a bundle, the value of the `model_name` variable is constructed using the `input_project_name` field defined in the template schema file. The value of this field value is the user input after a prompt.

```go
{{ define `cli_version` -}}
    v0.240.0
{{- end }}

{{ define `model_name` -}}
    {{ .input_project_name }}-model
{{- end }}
```

To see a complete example, see the [mlops-stacks template variables file](https://github.com/databricks/mlops-stacks/blob/main/library/template_variables.tmpl).
