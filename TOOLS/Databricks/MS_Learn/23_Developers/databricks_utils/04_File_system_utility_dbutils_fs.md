---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_utils/04_File_system_utility_dbutils_fs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-utils"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Utilities ( dbutils ) reference - File system utility (dbutils.fs)

[← Data utility (dbutils.data)](<03_Data_utility_dbutils_data.md>) · [Jobs utility (dbutils.jobs) →](<05_Jobs_utility_dbutils_jobs.md>) · section 4/9 of [Databricks Utilities ( dbutils ) reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - Understand and learn how to use Databricks Utilities to work with files, object storage, and secrets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-utils](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-utils); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The file system utility module contains commands to access [What is DBFS?](<../../06_Data_guides/dbfs.md>). To access [workspace files](<../../06_Data_guides/workspace.md>), use shell commands such as `%sh ls`, as there are some [limitations](<../../06_Data_guides/workspace.md#limits>) when using `dbutils.fs` commands with workspace files.

Warning

The Python implementation of all `dbutils.fs` methods uses `snake_case` rather than `camelCase` for keyword formatting.

For example, `dbutils.fs.help()` displays the option `extraConfigs` for `dbutils.fs.mount()`. However, in Python you would use the keyword `extra_configs`.

The following table lists the available commands for this utility, which you can retrieve using `dbutils.fs.help()`.

| Command | Description |
| --- | --- |
| [cp](#dbutils-fs-cp) | Copies a file or directory, possibly across FileSystems |
| [head](#dbutils-fs-head) | Returns up to the first 'max\_bytes' bytes of the given file as a String encoded in UTF-8 |
| [ls](#dbutils-fs-ls) | Lists the contents of a directory |
| [mkdirs](#dbutils-fs-mkdirs) | Creates the given directory if it does not exist, also creating any necessary parent directories |
| [mount](#dbutils-fs-mount) | Mounts the given source directory into DBFS at the given mount point |
| [mounts](#dbutils-fs-mounts) | Displays information about what is mounted within DBFS |
| [mv](#dbutils-fs-mv) | Moves a file or directory, possibly across FileSystems |
| [put](#dbutils-fs-put) | Writes the given String out to a file, encoded in UTF-8 |
| [refreshMounts](#dbutils-fs-refreshmounts) | Forces all machines in this cluster to refresh their mount cache, ensuring they receive the most recent information |
| [rm](#dbutils-fs-rm) | Removes a file or directory |
| [unmount](#dbutils-fs-unmount) | Deletes a DBFS mount point |
| [updateMount](#dbutils-fs-updatemount) | Similar to mount(), but updates an existing mount point instead of creating a new one |

Tip

In notebooks, you can use the `%fs` magic command to access DBFS. For example, `%fs ls /Volumes/main/default/my-volume/` is the same as `dbutils.fs.ls("/Volumes/main/default/my-volume/")`. See [magic commands](<../../20_Notebooks/notebooks_code/02_Code_languages_in_notebooks.md#mix-languages>).

### cp command (dbutils.fs.cp)

`cp(from: String, to: String, recurse: boolean = false): boolean`

Copies a file or directory, possibly across filesystems.

To display complete help for this command, run:

```
dbutils.fs.help("cp")
```

#### Example

This example copies the file named `data.csv` from `/Volumes/main/default/my-volume/` to `new-data.csv` in the same volume.

##### Python

```python
dbutils.fs.cp("/Volumes/main/default/my-volume/data.csv", "/Volumes/main/default/my-volume/new-data.csv")

# Out[4]: True
```

##### R

```r
dbutils.fs.cp("/Volumes/main/default/my-volume/data.csv", "/Volumes/main/default/my-volume/new-data.csv")

# [1] TRUE
```

##### Scala

```scala
dbutils.fs.cp("/Volumes/main/default/my-volume/data.csv", "/Volumes/main/default/my-volume/new-data.csv")

// res3: Boolean = true
```

### head command (dbutils.fs.head)

`head(file: String, max_bytes: int = 65536): String`

Returns up to the specified maximum number of bytes in the given file. The bytes are returned as a UTF-8 encoded string.

To display complete help for this command, run:

```
dbutils.fs.help("head")
```

#### Example

This example displays the first 25 bytes of the file `data.csv` located in `/Volumes/main/default/my-volume/`.

##### Python

```python
dbutils.fs.head("/Volumes/main/default/my-volume/data.csv", 25)

# [Truncated to first 25 bytes]
# Out[12]: 'Year,First Name,County,Se'
```

##### R

```r
dbutils.fs.head("/Volumes/main/default/my-volume/data.csv", 25)

# [1] "Year,First Name,County,Se"
```

##### Scala

```scala
dbutils.fs.head("/Volumes/main/default/my-volume/data.csv", 25)

// [Truncated to first 25 bytes]
// res4: String =
// "Year,First Name,County,Se"
```

### ls command (dbutils.fs.ls)

`ls(dir: String): Seq`

Lists the contents of a directory.

To display complete help for this command, run:

```
dbutils.fs.help("ls")
```

#### Example

This example displays information about the contents of `/Volumes/main/default/my-volume/`. The `modificationTime` field is available in Databricks Runtime 10.4 LTS and above. In R, `modificationTime` is returned as a string.

##### Python

```python
dbutils.fs.ls("/Volumes/main/default/my-volume/")

# Out[13]: [FileInfo(path='dbfs:/Volumes/main/default/my-volume/data.csv', name='data.csv', size=2258987, modificationTime=1711357839000)]
```

##### R

```r
dbutils.fs.ls("/Volumes/main/default/my-volume/")

# For prettier results from dbutils.fs.ls(<dir>), please use `%fs ls <dir>`

# [[1]]
# [[1]]$path
# [1] "/Volumes/main/default/my-volume/data.csv"

# [[1]]$name
# [1] "data.csv"

# [[1]]$size
# [1] 2258987

# [[1]]$isDir
# [1] FALSE

# [[1]]$isFile
# [1] TRUE

# [[1]]$modificationTime
# [1] "1711357839000"
```

##### Scala

```scala
dbutils.fs.ls("/tmp")

// res6: Seq[com.databricks.backend.daemon.dbutils.FileInfo] = WrappedArray(FileInfo(/Volumes/main/default/my-volume/data.csv, 2258987, 1711357839000))
```

### mkdirs command (dbutils.fs.mkdirs)

`mkdirs(dir: String): boolean`

Creates the given directory if it does not exist. Also creates any necessary parent directories.

To display complete help for this command, run:

```
dbutils.fs.help("mkdirs")
```

#### Example

This example creates the directory `my-data` within `/Volumes/main/default/my-volume/`.

##### Python

```python
dbutils.fs.mkdirs("/Volumes/main/default/my-volume/my-data")

# Out[15]: True
```

##### R

```r
dbutils.fs.mkdirs("/Volumes/main/default/my-volume/my-data")

# [1] TRUE
```

##### Scala

```scala
dbutils.fs.mkdirs("/Volumes/main/default/my-volume/my-data")

// res7: Boolean = true
```

### mount command (dbutils.fs.mount)

`mount(source: String, mountPoint: String, encryptionType: String = "",`
 `owner: String = null, extraConfigs: Map = Map.empty[String, String]): boolean`

Mounts the specified source directory into DBFS at the specified mount point.

Note

Databricks recommends moving away from `dbutils.fs.mount` as it is not compatible with Databricks serverless compute architecture. Use Unity Catalog external location with external volumes instead.

To display complete help for this command, run:

```
dbutils.fs.help("mount")
```

#### Example

##### Python

```python
dbutils.fs.mount(
  source = "wasbs://<container-name>@<storage-account-name>.blob.core.windows.net",
  mount_point = "/mnt/<mount-name>",
  extra_configs = {"<conf-key>":dbutils.secrets.get(scope = "<scope-name>", key = "<key-name>")})
```

##### Scala

```scala
dbutils.fs.mount(
  source = "wasbs://<container-name>@<storage-account-name>.blob.core.windows.net/<directory-name>",
  mountPoint = "/mnt/<mount-name>",
  extraConfigs = Map("<conf-key>" -> dbutils.secrets.get(scope = "<scope-name>", key = "<key-name>")))
```

For additional code examples, see [Connect to Azure Data Lake Storage and Blob Storage](https://learn.microsoft.com/en-us/azure/databricks/connect/storage/azure-storage).

### mounts command (dbutils.fs.mounts)

`mounts: Seq`

Displays information about what is currently mounted within DBFS.

Note

Databricks recommends moving away from `dbutils.fs.mounts` as it is not compatible with Databricks serverless compute architecture.

To display complete help for this command, run:

```
dbutils.fs.help("mounts")
```

#### Example

Warning

Call `dbutils.fs.refreshMounts()` on all other running clusters to propagate the new mount. See [refreshMounts command (dbutils.fs.refreshMounts)](#dbutils-fs-refreshmounts).

##### Python

```python
dbutils.fs.mounts()
```

##### Scala

```scala
dbutils.fs.mounts()
```

For additional code examples, see [Connect to Azure Data Lake Storage and Blob Storage](https://learn.microsoft.com/en-us/azure/databricks/connect/storage/azure-storage).

### mv command (dbutils.fs.mv)

`mv(from: String, to: String, recurse: boolean = false): boolean`

Moves a file or directory, possibly across filesystems. A move is a copy followed by a delete, even for moves within filesystems.

To display complete help for this command, run:

```
dbutils.fs.help("mv")
```

#### Example

This example moves the file `rows.csv` from `/Volumes/main/default/my-volume/` to `/Volumes/main/default/my-volume/my-data/`.

##### Python

```python
dbutils.fs.mv("/Volumes/main/default/my-volume/rows.csv", "/Volumes/main/default/my-volume/my-data/")

# Out[2]: True
```

##### R

```r
dbutils.fs.mv("/Volumes/main/default/my-volume/rows.csv", "/Volumes/main/default/my-volume/my-data/")

# [1] TRUE
```

##### Scala

```scala
dbutils.fs.mv("/Volumes/main/default/my-volume/rows.csv", "/Volumes/main/default/my-volume/my-data/")

// res1: Boolean = true
```

### put command (dbutils.fs.put)

`put(file: String, contents: String, overwrite: boolean = false): boolean`

Writes the specified string to a file. The string is UTF-8 encoded.

To display complete help for this command, run:

```
dbutils.fs.help("put")
```

#### Example

This example writes the string `Hello, Databricks!` to a file named `hello.txt` in `/Volumes/main/default/my-volume/`. If the file exists, it will be overwritten.

##### Python

```python
dbutils.fs.put("/Volumes/main/default/my-volume/hello.txt", "Hello, Databricks!", True)

# Wrote 2258987 bytes.
# Out[6]: True
```

##### R

```r
dbutils.fs.put("/Volumes/main/default/my-volume/hello.txt", "Hello, Databricks!", TRUE)

# [1] TRUE
```

##### Scala

```scala
dbutils.fs.put("/Volumes/main/default/my-volume/hello.txt", "Hello, Databricks!", true)

// Wrote 2258987 bytes.
// res2: Boolean = true
```

### refreshMounts command (dbutils.fs.refreshMounts)

`refreshMounts: boolean`

Forces all machines in the cluster to refresh their mount cache, ensuring they receive the most recent information.

To display complete help for this command, run:

```
dbutils.fs.help("refreshMounts")
```

#### Example

##### Python

```python
dbutils.fs.refreshMounts()
```

##### Scala

```scala
dbutils.fs.refreshMounts()
```

For additiional code examples, see [Connect to Azure Data Lake Storage and Blob Storage](https://learn.microsoft.com/en-us/azure/databricks/connect/storage/azure-storage).

### rm command (dbutils.fs.rm)

`rm(dir: String, recurse: boolean = false): boolean`

Removes a file or directory and, optionally, all of its contents. If a file is specified, the `recurse` parameter is ignored. If a directory is specified, an error occurs when `recurse` is disabled and the directory is not empty.

To display complete help for this command, run:

```
dbutils.fs.help("rm")
```

#### Example

This example removes the entire directory `/Volumes/main/default/my-volume/my-data/` including its contents.

##### Python

```python
dbutils.fs.rm("/Volumes/main/default/my-volume/my-data/", True)

# Out[8]: True
```

##### R

```r
dbutils.fs.rm("/Volumes/main/default/my-volume/my-data/", TRUE)

# [1] TRUE
```

##### Scala

```scala
dbutils.fs.rm("/Volumes/main/default/my-volume/my-data/", true)

// res6: Boolean = true
```

### unmount command (dbutils.fs.unmount)

`unmount(mountPoint: String): boolean`

Deletes a DBFS mount point.

Warning

To avoid errors, never modify a mount point while other jobs are reading or writing to it. After modifying a mount, always run `dbutils.fs.refreshMounts()` on all other running clusters to propagate any mount updates. See [refreshMounts command (dbutils.fs.refreshMounts)](<_index.md>).

To display complete help for this command, run:

```
dbutils.fs.help("unmount")
```

#### Example

```python
dbutils.fs.unmount("/mnt/<mount-name>")
```

For additional code examples, see [Connect to Azure Data Lake Storage and Blob Storage](https://learn.microsoft.com/en-us/azure/databricks/connect/storage/azure-storage).

### updateMount command (dbutils.fs.updateMount)

`updateMount(source: String, mountPoint: String, encryptionType: String = "",`
 `owner: String = null, extraConfigs: Map = Map.empty[String, String]): boolean`

Similar to the `dbutils.fs.mount` command, but updates an existing mount point instead of creating a new one. Returns an error if the mount point is not present.

Warning

To avoid errors, never modify a mount point while other jobs are reading or writing to it. After modifying a mount, always run `dbutils.fs.refreshMounts()` on all other running clusters to propagate any mount updates. See [refreshMounts command (dbutils.fs.refreshMounts)](<_index.md>).

This command is available in Databricks Runtime 10.4 LTS and above.

To display complete help for this command, run:

```
dbutils.fs.help("updateMount")
```

#### Example

##### Python

```python
dbutils.fs.updateMount(
  source = "wasbs://<container-name>@<storage-account-name>.blob.core.windows.net",
  mount_point = "/mnt/<mount-name>",
  extra_configs = {"<conf-key>":dbutils.secrets.get(scope = "<scope-name>", key = "<key-name>")})
```

##### Scala

```scala
dbutils.fs.updateMount(
  source = "wasbs://<container-name>@<storage-account-name>.blob.core.windows.net/<directory-name>",
  mountPoint = "/mnt/<mount-name>",
  extraConfigs = Map("<conf-key>" -> dbutils.secrets.get(scope = "<scope-name>", key = "<key-name>")))
```
