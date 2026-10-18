---
id: "TOOLS/Databricks/MS_Learn/25_Administration/policy_definition/02_Configure_policy_definitions_using"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policy-definition"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute policy reference - Configure policy definitions using UI elements

[← What are policy definitions?](<01_What_are_policy_definitions.md>) · [Supported attributes →](<03_Supported_attributes.md>) · section 2/6 of [Compute policy reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn about the available attributes you can use when defining a compute policy.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policy-definition](https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policy-definition); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The policy form allows you to configure policy definitions using dropdown menus and other UI elements. This means admins can write policies without having to learn or reference the policy syntax.

The form also supports editing the full policy definition directly as JSON. To edit the JSON:

- Click the **Edit definition as JSON** button in the **Definition** section's **Advanced options** to open a JSON editor.
- Click the **JSON** tab to view the definition JSON. From this tab, you can also click **Edit definition as JSON** to open the editor.

Additionally, individual JSON rules can be added to the **Custom JSON** field under **Advanced options**.

![New compute policy form](<../../_media/new_policy_form_a6103a_e0aa38.png>)

### Known limitations using the new policy form

If a policy is not supported by the new compute policy form, any incompatible definitions will appear in the custom JSON field in the **Advanced options** section. For the fields below, only a subset of valid policies are supported:

- **workload\_type**: Policy must define both `workload_type.clients.notebooks` and `workload_type.clients.jobs`. Each of these rules must be fixed to either `true` or `false`.
- **dbus\_per\_hour**: Only range policies that specify `maxValue` and do not specify `minValue` are supported.
- **ssh\_public\_keys**: Only fixed policies are supported. The `ssh_public_keys` policies must not skip any indices. For example, `ssh_public_keys.0`, `ssh_public_keys.1`, `ssh_public_keys.2` is valid, but `ssh_public_keys.0`, `ssh_public_keys.2`, `ssh_public_keys.3` is not valid.
- **cluster\_log\_conf**: The `cluster_log_conf.path` cannot be an allowlist or blocklist.
- **init\_scripts**: Indexed policies (that is, `init_scripts.0.volumes.destination`) must be fixed. Wildcard policies (that is, `init_scripts.*.volumes.destination`) must be forbidden. Indexed policies must not skip any indices.
