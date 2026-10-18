---
id: "TOOLS/Databricks/MS_Learn/25_Administration/policies/01_What_are_compute_policies_Create_a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage compute policies - What are compute policies? + Create a policy

[← overview](<_index.md>) · [Policy permissions →](<02_Policy_permissions.md>) · section 1/5 of [Create and manage compute policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to use policies that restrict cluster creation capabilities for users and user groups according to a predefined set of rules.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policies](https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## What are compute policies?

A policy is a tool workspace admins can use to limit a user or group's compute creation permissions based on a set of policy rules.

Policies provide the following benefits:

- Limit users to creating clusters with prescribed settings.
- Limit users to creating a certain number of clusters.
- Simplify the user interface and enable more users to create their own clusters (by fixing and hiding some values).
- Control cost by limiting per-cluster maximum cost (by setting limits on attributes whose values contribute to hourly price).
- Enforce cluster-scoped library installations.

Note

These instructions use the policy UI, which allows you to configure policy definitions using dropdown menus and other UI elements. You can also edit the full policy definition as JSON. For more information, see [Configure policy definitions using UI elements](<../policy_definition/_index.md>).

To create a policy:

1. Click ![compute icon](<../../_media/compute_icon_ab0f0a_621374.png>) **Compute** in the sidebar.
2. Click the **Policies** tab.
3. Click **Create policy**.
4. Name the policy. Policy names are case-insensitive.
5. Optionally, select a policy family from the **Family** dropdown. This determines the template from which you build the policy.
6. Enter a **Description** of the policy. This helps others know the purpose of the policy.
7. Under **Advanced options**, you can specify the cluster type, max compute resources per user, and max DBUs per hour.
8. In the **Definitions** tab, add new definitions or edit inherited definitions. Add JSON rules in the **Advanced options** section, or click the **Edit definition as JSON** button to edit the entire policy definition as JSON.
9. In the **Tags** section, define rules around custom tags
10. In the **Libraries** tab, add any compute-scoped libraries that you want the policy to install on the compute. See [Add libraries to a policy](#libraries).
11. Click **Create**.

To update the policy permissions, open the policy's overview page and click **See all permissions** to open the permissions modal.

### Use a policy family

When you create a policy, you can choose to use a policy family. Policy families are Azure Databricks-provided policy templates with pre-populated rules, designed to address common compute use cases.

When using a policy family, the rules for your policy are inherited from the policy family. After selecting a policy family, you can create the policy as-is, or choose to add rules or override the given rules. For more on policy families, see [Default policies and policy families](<../policy_families.md>).

### Add libraries to a policy

You can add [libraries](<../../18_Compute/libraries/_index.md>) to a policy so libraries are automatically installed on compute resources. You can add a maximum of 500 libraries to a policy.

Note

You may have previously added compute-scoped libraries using init scripts. Databricks recommends using compute policies instead of init scripts to install libraries.

To add a library to your policy:

1. At the bottom of the **Create policy** page, click the **Libraries** tab.
2. Click **Add library**.
3. Select one of the **Library Source** options, then follow the instructions as outlined below:

   | Library source | Instructions |
   | --- | --- |
   | **Workspace** | Select a workspace file or upload a Whl, zipped wheelhouse (with `*.wheelhouse.whl` extension), JAR, ZIP, tar, or requirements.txt file. See [Install libraries from workspace files](<../../18_Compute/workspace_files_libraries.md>) |
   | **Volumes** | Select a Whl, JAR, or requirements.txt file from a volume. See [Install libraries from a volume](<../../18_Compute/volume_libraries.md>). |
   | **File Path/ADLS** | Select the library type and provide the full URI to the library object (for example: `abfss://container-name@storage-account-name.dfs.core.windows.net/path/to/library.whl`). See [Install libraries from object storage](<../../18_Compute/object_storage_libraries.md>). |
   | **PyPI** | Enter a PyPI package name. See [PyPI package](<../../18_Compute/package_repositories.md#pypi-libraries>). |
   | **Maven** | Specify a Maven coordinate. See [Maven or Spark package](<../../18_Compute/package_repositories.md#maven-libraries>). |
   | **CRAN** | Enter the name of a package. See [CRAN package](<../../18_Compute/package_repositories.md#cran-libraries>). |
   | **DBFS** (Deprecated) | Load a JAR or Whl file to the DBFS root. This is deprecated and not a recommended pattern. |
4. Click **Add**.

#### Effect of adding libraries to policies

If you add libraries to a policy:

- Users can't install or uninstall compute-scoped libraries on compute that use this policy.
- Libraries configured through the UI, REST API, or CLI on existing compute are removed the next time the compute restarts.
- Dependency libraries for tasks that use this policy in jobs compute resources are disabled.
