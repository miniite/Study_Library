---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/update_language_versions/04_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/update-language-versions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update language stack versions in Azure Functions - Troubleshooting

[← Verify the update](<03_Verify_the_update.md>) · [overview ↑](<_index.md>) · section 4/4 of [Update language stack versions in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Find out how to update the version of the native language used by a function app in Azure Functions, including configurations with multiple slots.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/update-language-versions](https://learn.microsoft.com/en-us/azure/azure-functions/update-language-versions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you experience issues after updating the language version, use the following guidance to resolve common problems:

### Function app doesn't start

**Symptoms:** The function app status shows as **Stopped** or continuously restarts.

**Solutions:**

1. Check the application logs in the Azure portal:
   - Navigate to your function app and select **Monitoring** > **Log stream**.
   - Look for error messages related to runtime or language version mismatches.

1. Verify that all dependencies are compatible with the new language version:
   - For .NET, ensure NuGet packages support the target framework.
   - For Python, check that package versions in `requirements.txt` are compatible.
   - For Node.js, verify `package.json` dependencies support the new Node version.

1. Check the [extension bundle version](<../../05_Triggers_and_Bindings/functions_bindings_register.md#extension-bundles>) in your `host.json` file. Older bundles might not support newer language versions.

### Functions fail with runtime errors

**Symptoms:** Individual functions fail when triggered, with errors in the logs.

**Solutions:**

1. Review breaking changes for your language version:
   ::: zone pivot="programming-language-csharp"
   - See [Breaking changes in .NET](https://learn.microsoft.com/en-us/dotnet/core/compatibility/breaking-changes) for your target version.
   ::: zone-end
   ::: zone pivot="programming-language-java"
   - Review [Java release notes](https://www.oracle.com/java/technologies/javase-downloads.html) for migration guidance.
   ::: zone-end
   ::: zone pivot="programming-language-javascript,programming-language-typescript"
   - Check [Node.js release notes](https://nodejs.org/en/about/previous-releases) for breaking changes.
   ::: zone-end
   ::: zone pivot="programming-language-python"
   - See [What's new in Python](https://docs.python.org/3/whatsnew/) for version-specific changes.
   ::: zone-end
   ::: zone pivot="programming-language-powershell"
   - Review [PowerShell release notes](https://learn.microsoft.com/en-us/powershell/scripting/whats-new/overview) for changes.
   ::: zone-end

1. Update binding extensions to versions compatible with your new language version.

1. Test functions locally with the new language version before redeploying.

### Extension version conflicts

**Symptoms:** Errors that mention "extension" or "binding" version incompatibilities.

**Solutions:**

1. Update the [extension bundle](<../../05_Triggers_and_Bindings/functions_bindings_register.md#extension-bundles>) version in `host.json` to version 4.x or later.
   ```json
   {
     "version": "2.0",
     "extensionBundle": {
       "id": "Microsoft.Azure.Functions.ExtensionBundle",
       "version": "[4.*, 5.0.0)"
     }
   }
   ```

1. For .NET projects that use explicit extension references, update all `Microsoft.Azure.WebJobs.Extensions.*` packages to their latest versions.

### Rolling back the update

If you need to revert to the previous language version:

1. If you used a staging slot:
   - Swap the staging slot back to production.
   - Update the staging slot back to the previous version for future attempts.

1. If you updated production directly:
   - Follow the same update steps in this article but specify your previous language version.
   - Redeploy your previous code version.

1. Monitor your function app to ensure it returns to normal operation.

> **Tip**
> To avoid issues, always test language version updates in a staging slot before applying them to production. Create a backup of your function app configuration before making changes.

## Related content

> [!div class="nextstepaction"]
> [Java developer guide](<../../04_Languages_and_Development/functions_reference_java/_index.md>)

> [!div class="nextstepaction"]
> [C# isolated worker process guide](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>)

> [!div class="nextstepaction"]
> [Node.js developer guide](<../../04_Languages_and_Development/functions_reference_node/_index.md>)

> [!div class="nextstepaction"]
> [Python developer guide](<../../04_Languages_and_Development/functions_reference_python/_index.md>)

> [!div class="nextstepaction"]
> [PowerShell developer guide](<../../04_Languages_and_Development/functions_reference_powershell/_index.md>)

> [!div class="nextstepaction"]
> [Go developer reference](<../../04_Languages_and_Development/functions_reference_go/_index.md>)
