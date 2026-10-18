---
id: "TOOLS/Databricks/MS_Learn/23_Developers/scala_java_uc/03_Build_in_a_notebook"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/scala-java-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Scala and Java user-defined functions (UDFs) in Unity Catalog - Build in a notebook

[← Build locally](<02_Build_locally.md>) · [Register your UDF in Unity Catalog →](<04_Register_your_UDF_in_Unity_Catalog.md>) · section 3/8 of [Scala and Java user-defined functions (UDFs) in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Create, register, and govern Scala and Java UDFs in Unity Catalog on Azure Databricks, including building JAR files, registering functions, and managing permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/scala-java-uc](https://learn.microsoft.com/en-us/azure/databricks/udf/scala-java-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can compile a UDF, package it as a JAR, and upload it to a Unity Catalog volume directly from a Azure Databricks notebook. This approach works for small, dependency-free UDFs. For UDFs with third-party libraries, use [Build locally](#build-locally).

The following Python cell writes a Java UDF that cleans a string (trims whitespace, collapses repeated spaces, and lowercases), compiles it with JDK 17, packages it as a JAR, and copies it to a Unity Catalog volume. Update the `volume_path` to point to an existing volume you have `WRITE VOLUME` permission on.

```python
import os
import subprocess
import shutil

build_dir = "/tmp/udf_build"
package_dir = f"{build_dir}/src/com/databricks/udf"
classes_dir = f"{build_dir}/classes"
os.makedirs(package_dir, exist_ok=True)
os.makedirs(classes_dir, exist_ok=True)

# The UDF handler: a public static method on a plain Java class.
# The doubled backslashes produce a single backslash in the Java source (\\s+).
udf_code = """package com.databricks.udf;
public class StringCleanUDF {
    public static String clean(String input) {
        if (input == null) return null;
        return input.trim().replaceAll("\\\\s+", " ").toLowerCase();
    }
}
"""
with open(f"{package_dir}/StringCleanUDF.java", "w") as f:
    f.write(udf_code)

# Compile with JDK 17 to match Environment Version 4.
subprocess.run(
    ["javac", "--release", "17", "-d", classes_dir, f"{package_dir}/StringCleanUDF.java"],
    check=True,
)

# Package the compiled class into a JAR.
jar_path = f"{build_dir}/string_clean_udf.jar"
subprocess.run(["jar", "cf", jar_path, "-C", classes_dir, "."], check=True)

# Copy the JAR to a Unity Catalog volume.
volume_path = "/Volumes/my_catalog/my_schema/udf_jars/string_clean_udf.jar"
os.makedirs(os.path.dirname(volume_path), exist_ok=True)
shutil.copy2(jar_path, volume_path)

print(f"JAR uploaded to: {volume_path}")
```

After the JAR is in the volume, [register the UDF](#register-your-udf-in-uc). Use `LANGUAGE JAVA` and set the `HANDLER` to the fully qualified method, such as `com.databricks.udf.StringCleanUDF.clean`.
