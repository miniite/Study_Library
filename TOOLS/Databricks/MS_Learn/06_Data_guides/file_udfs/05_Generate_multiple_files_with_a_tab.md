---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/file_udfs/05_Generate_multiple_files_with_a_tab"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/unstructured/file-udfs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Process files with UDFs - Generate multiple files with a table UDF (UDTF)

[← Detect a file's type from its bytes](<04_Detect_a_file_s_type_from_its_byte.md>) · [Govern FILE columns with row filters →](<06_Govern_FILE_columns_with_row_filte.md>) · section 5/8 of [Process files with UDFs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Process FILE columns with user-defined functions (UDFs) in Python, Scala, and SQL on Azure Databricks: read file bytes, extract image and video metadata, and generate derived files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/unstructured/file-udfs](https://learn.microsoft.com/en-us/azure/databricks/unstructured/file-udfs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To turn one input file into many output files, such as when splitting a video into frames, use a table UDF (UDTF). The UDTF takes a `FILE` as input and yields one row per output file, creating each file with `FileRef.from_bytes()`. Declare the file column as `FILE` in the UDTF's `returnType` schema. For general UDTF authoring, see [Python user-defined table functions (UDTFs)](<../../23_Developers/python_udtf/_index.md>).

When a UDTF (or any UDF) writes new files with `FileRef.from_bytes`, your code must meet the following requirements:

- **Create the target volume before you run the UDTF.** A Python worker can't create a top-level volume. Create it with `CREATE VOLUME IF NOT EXISTS`. Inside an existing volume, `os.makedirs()` can create subdirectories, but not the volume itself.
- **Pass an absolute `dbfs:` path.** Returning a `FileRef` to a Delta Lake table requires a `dbfs:` URI, such as `dbfs:/Volumes/my_catalog/my_schema/frames/frame_00000.jpg`. A bare path raises `DELTA_VIOLATE_CONSTRAINT_WITH_VALUES`.
- **Verify writes are idempotent.** Delete or skip files that already exist before writing. Because `FileRef.from_bytes` writes with exclusive-create flags, writing over an existing file raises `FileExistsError`.

### Example: Extract video frames

The following UDTF reads a video `FILE`, extracts each frame with the `av` (PyAV) library, writes it to a volume, and yields one row per frame:

```python
import io
import os
import av
from pyspark.sql.functions import udtf
from pyspark.sql.types import FileRef

@udtf(returnType="clip_id STRING, frame_index INT, frame FILE")
class ExtractFrames:
    def __init__(self):
        self.output_dir = "/Volumes/my_catalog/my_schema/frames/"
        os.makedirs(self.output_dir, exist_ok=True)

    def eval(self, video: FileRef):
        clip_id = video.uri.split("/")[-1].split(".")[0]
        container = av.open(video.as_local_file())
        stream = container.streams.video[0]
        for i, frame in enumerate(container.decode(stream)):
            buffer = io.BytesIO()
            frame.to_image().save(buffer, format="JPEG")

            local_path = os.path.join(self.output_dir, f"{clip_id}_frame_{i:05d}.jpg")
            if os.path.exists(local_path):
                os.remove(local_path)

            yield (
                clip_id,
                i,
                FileRef.from_bytes(buffer.getvalue(), path=f"dbfs:{local_path}", content_type="image/jpeg"),
            )
        container.close()

spark.udtf.register("extract_frames", ExtractFrames)
```

Create the target table with a `FILE EXTERNAL` column, then call the UDTF with `LATERAL` to expand each video into one row per frame:

```sql
CREATE TABLE my_catalog.my_schema.drive_frames (
  clip_id STRING,
  frame_index INT,
  frame FILE EXTERNAL
);

INSERT INTO my_catalog.my_schema.drive_frames
  SELECT *
  FROM my_catalog.my_schema.drive_clips AS c
  JOIN LATERAL extract_frames(c.video) AS f;
```
