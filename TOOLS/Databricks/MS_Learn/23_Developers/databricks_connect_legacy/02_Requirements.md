---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_connect_legacy/02_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Connect for Databricks Runtime 12.2 LTS and below - Requirements

[← Overview](<01_Overview.md>) · [Set up the client →](<03_Set_up_the_client.md>) · section 2/20 of [Databricks Connect for Databricks Runtime 12.2 LTS and below](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/20)** - Learn how to use Databricks Connect to connect your favorite IDE, notebook server, or custom applications to Azure Databricks clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section lists the requirements for Databricks Connect.

- Only the following Databricks Runtime versions are supported:

  - Databricks Runtime 12.2 LTS ML, Databricks Runtime 12.2 LTS
  - Databricks Runtime 11.3 LTS ML, Databricks Runtime 11.3 LTS
  - Databricks Runtime 10.4 LTS ML, Databricks Runtime 10.4 LTS
  - Databricks Runtime 9.1 LTS ML, Databricks Runtime 9.1 LTS
  - Databricks Runtime 7.3 LTS
- You must install Python 3 on your development machine, and the minor version of your client Python installation must be the same as the minor Python version of your Azure Databricks cluster. The following table shows the Python version installed with each Databricks Runtime.

  | Databricks Runtime version | Python version |
  | --- | --- |
  | 12.2 LTS ML, 12.2 LTS | 3.9 |
  | 11.3 LTS ML, 11.3 LTS | 3.9 |
  | 10.4 LTS ML, 10.4 LTS | 3.8 |
  | 9.1 LTS ML, 9.1 LTS | 3.8 |
  | 7.3 LTS | 3.7 |

  Databricks strongly recommends that you have a Python *virtual environment* activated for each Python version that you use with Databricks Connect. Python virtual environments help to make sure that you are using the correct versions of Python and Databricks Connect together. This can help to reduce the time spent resolving related technical issues.

  For example, if you're using [venv](https://docs.python.org/3/library/venv.html) on your development machine and your cluster is running Python 3.9, you must create a `venv` environment with that version. The following example command generates the scripts to activate a `venv` environment with Python 3.9, and this command then places those scripts within a hidden folder named `.venv` within the current working directory:

  ```bash
  # Linux and macOS
  python3.9 -m venv ./.venv

  # Windows
  python3.9 -m venv .\.venv
  ```

  To use these scripts to activate this `venv` environment, see [How venvs work](https://docs.python.org/3/library/venv.html#how-venvs-work).

  As another example, if you're using [Conda](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html) on your development machine and your cluster is running Python 3.9, you must create a Conda environment with that version, for example:

  ```bash
  conda create --name dbconnect python=3.9
  ```

  To activate the Conda environment with this environment name, run `conda activate dbconnect`.
- The Databricks Connect major and minor package version must always match your Databricks Runtime version. Databricks recommends that you always use the most recent package of Databricks Connect that matches your Databricks Runtime version. For example, when you use a Databricks Runtime 12.2 LTS cluster, you must also use the `databricks-connect==12.2.*` package.

  Note

  See the [Databricks Connect release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/dbconnect/) for a list of available Databricks Connect releases and maintenance updates.
- Java Runtime Environment (JRE) 8. The client has been tested with the OpenJDK 8 JRE. The client does not support Java 11.

Note

On Windows, if you see an error that Databricks Connect cannot find `winutils.exe`, see [Cannot find `winutils.exe` on Windows](#cannot-find-winutilsexe-on-windows-legacy).
