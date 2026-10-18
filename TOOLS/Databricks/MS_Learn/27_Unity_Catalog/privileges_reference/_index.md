---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference

**Learn page, split into 57 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page is a reference for Unity Catalog privileges and the securable objects they apply to.

For detailed descriptions of each securable object type, see [Unity Catalog securable objects reference](<../securable_objects/_index.md>). To learn how to grant privileges in Unity Catalog, see [Show, grant, and revoke privileges](<../manage_privileges/_index.md>).

Note

This page refers to the Unity Catalog privileges and inheritance model in Privilege Model version 1.0. If you created your Unity Catalog metastore during the public preview (before August 25, 2022), you might be on an earlier privilege model that doesn't support the current inheritance model. You can upgrade to Privilege Model version 1.0 to get [privilege inheritance](<../permissions_concepts/_index.md>). See [Upgrade to privilege inheritance](https://learn.microsoft.com/en-us/azure/databricks/archive/unity-catalog/upgrade-privilege-model).

## Sections (read in order)

1. [Securable objects in Unity Catalog](<01_Securable_objects_in_Unity_Catalog.md>)
2. [What privileges apply to each securable object?](<02_What_privileges_apply_to_each_secu.md>)
3. [Overview of privileges in Unity Catalog](<03_Overview_of_privileges_in_Unity_Ca.md>)
4. [Detailed Unity Catalog privileges reference](<04_Detailed_Unity_Catalog_privileges.md>)
5. [Detailed Unity Catalog privileges reference - ACCESS](<05_Detailed_Unity_Catalog_privileges.md>)
6. [Detailed Unity Catalog privileges reference - ALL PRIVILEGES](<06_Detailed_Unity_Catalog_privileges.md>)
7. [Detailed Unity Catalog privileges reference - APPLY TAG](<07_Detailed_Unity_Catalog_privileges.md>)
8. [Detailed Unity Catalog privileges reference - BROWSE](<08_Detailed_Unity_Catalog_privileges.md>)
9. [Detailed Unity Catalog privileges reference - CREATE CATALOG](<09_Detailed_Unity_Catalog_privileges.md>)
10. [Detailed Unity Catalog privileges reference - CREATE CLEAN ROOM](<10_Detailed_Unity_Catalog_privileges.md>)
11. [Detailed Unity Catalog privileges reference - CREATE CONNECTION](<11_Detailed_Unity_Catalog_privileges.md>)
12. [Detailed Unity Catalog privileges reference - CREATE EXTERNAL LOCATION](<12_Detailed_Unity_Catalog_privileges.md>)
13. [Detailed Unity Catalog privileges reference - CREATE EXTERNAL METADATA](<13_Detailed_Unity_Catalog_privileges.md>)
14. [Detailed Unity Catalog privileges reference - CREATE EXTERNAL TABLE](<14_Detailed_Unity_Catalog_privileges.md>)
15. [Detailed Unity Catalog privileges reference - CREATE EXTERNAL VOLUME](<15_Detailed_Unity_Catalog_privileges.md>)
16. [Detailed Unity Catalog privileges reference - CREATE FEATURE](<16_Detailed_Unity_Catalog_privileges.md>)
17. [Detailed Unity Catalog privileges reference - CREATE FOREIGN CATALOG](<17_Detailed_Unity_Catalog_privileges.md>)
18. [Detailed Unity Catalog privileges reference - CREATE FOREIGN SECURABLE](<18_Detailed_Unity_Catalog_privileges.md>)
19. [Detailed Unity Catalog privileges reference - CREATE FUNCTION](<19_Detailed_Unity_Catalog_privileges.md>)
20. [Detailed Unity Catalog privileges reference - CREATE MANAGED STORAGE](<20_Detailed_Unity_Catalog_privileges.md>)
21. [Detailed Unity Catalog privileges reference - CREATE MATERIALIZED VIEW](<21_Detailed_Unity_Catalog_privileges.md>)
22. [Detailed Unity Catalog privileges reference - CREATE MODEL](<22_Detailed_Unity_Catalog_privileges.md>)
23. [Detailed Unity Catalog privileges reference - CREATE MODEL VERSION](<23_Detailed_Unity_Catalog_privileges.md>)
24. [Detailed Unity Catalog privileges reference - CREATE SCHEMA](<24_Detailed_Unity_Catalog_privileges.md>)
25. [Detailed Unity Catalog privileges reference - CREATE SECRET](<25_Detailed_Unity_Catalog_privileges.md>)
26. [Detailed Unity Catalog privileges reference - CREATE SERVICE](<26_Detailed_Unity_Catalog_privileges.md>)
27. [Detailed Unity Catalog privileges reference - CREATE SERVICE CREDENTIAL](<27_Detailed_Unity_Catalog_privileges.md>)
28. [Detailed Unity Catalog privileges reference - CREATE STORAGE CREDENTIAL](<28_Detailed_Unity_Catalog_privileges.md>)
29. [Detailed Unity Catalog privileges reference - CREATE TABLE](<29_Detailed_Unity_Catalog_privileges.md>)
30. [Detailed Unity Catalog privileges reference - CREATE VOLUME](<30_Detailed_Unity_Catalog_privileges.md>)
31. [Detailed Unity Catalog privileges reference - DELETE](<31_Detailed_Unity_Catalog_privileges.md>)
32. [Detailed Unity Catalog privileges reference - EXECUTE](<32_Detailed_Unity_Catalog_privileges.md>)
33. [Detailed Unity Catalog privileges reference - EXECUTE CLEAN ROOM TASK](<33_Detailed_Unity_Catalog_privileges.md>)
34. [Detailed Unity Catalog privileges reference - EXTERNAL USE LOCATION](<34_Detailed_Unity_Catalog_privileges.md>)
35. [Detailed Unity Catalog privileges reference - EXTERNAL USE SCHEMA](<35_Detailed_Unity_Catalog_privileges.md>)
36. [Detailed Unity Catalog privileges reference - INSERT](<36_Detailed_Unity_Catalog_privileges.md>)
37. [Detailed Unity Catalog privileges reference - MANAGE](<37_Detailed_Unity_Catalog_privileges.md>)
38. [Detailed Unity Catalog privileges reference - MANAGE ACCESS CONTROL](<38_Detailed_Unity_Catalog_privileges.md>)
39. [Detailed Unity Catalog privileges reference - MANAGE ALLOWLIST](<39_Detailed_Unity_Catalog_privileges.md>)
40. [Detailed Unity Catalog privileges reference - MODIFY](<40_Detailed_Unity_Catalog_privileges.md>)
41. [Detailed Unity Catalog privileges reference - MODIFY CLEAN ROOM](<41_Detailed_Unity_Catalog_privileges.md>)
42. [Detailed Unity Catalog privileges reference - READ FEATURE](<42_Detailed_Unity_Catalog_privileges.md>)
43. [Detailed Unity Catalog privileges reference - READ FILES](<43_Detailed_Unity_Catalog_privileges.md>)
44. [Detailed Unity Catalog privileges reference - READ METADATA](<44_Detailed_Unity_Catalog_privileges.md>)
45. [Detailed Unity Catalog privileges reference - READ SECRET](<45_Detailed_Unity_Catalog_privileges.md>)
46. [Detailed Unity Catalog privileges reference - READ VOLUME](<46_Detailed_Unity_Catalog_privileges.md>)
47. [Detailed Unity Catalog privileges reference - REFERENCE SECRET](<47_Detailed_Unity_Catalog_privileges.md>)
48. [Detailed Unity Catalog privileges reference - REFRESH](<48_Detailed_Unity_Catalog_privileges.md>)
49. [Detailed Unity Catalog privileges reference - SELECT](<49_Detailed_Unity_Catalog_privileges.md>)
50. [Detailed Unity Catalog privileges reference - UPDATE](<50_Detailed_Unity_Catalog_privileges.md>)
51. [Detailed Unity Catalog privileges reference - USE CATALOG](<51_Detailed_Unity_Catalog_privileges.md>)
52. [Detailed Unity Catalog privileges reference - USE CONNECTION](<52_Detailed_Unity_Catalog_privileges.md>)
53. [Detailed Unity Catalog privileges reference - USE SCHEMA](<53_Detailed_Unity_Catalog_privileges.md>)
54. [Detailed Unity Catalog privileges reference - WRITE FILES](<54_Detailed_Unity_Catalog_privileges.md>)
55. [Detailed Unity Catalog privileges reference - WRITE SECRET](<55_Detailed_Unity_Catalog_privileges.md>)
56. [Detailed Unity Catalog privileges reference - WRITE VOLUME](<56_Detailed_Unity_Catalog_privileges.md>)
57. [Privileges that apply only to OpenSharing or Databricks Marketplace](<57_Privileges_that_apply_only_to_Open.md>)
