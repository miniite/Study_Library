---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/sql_server_storage_guide/05_On_disk_write_caching_risks"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server I/O fundamentals - On-disk write caching risks

[← Transactional integrity and SQL Server recovery](<04_Transactional_integrity_and_SQL_Se.md>) · [Use storage caches with SQL Server →](<06_Use_storage_caches_with_SQL_Server.md>) · section 5/10 of [SQL Server I/O fundamentals](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/10)** - Learn how storage choice and caching affect SQL Server performance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-storage-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Most storage device caching controllers perform write caching. You can't always disable the write caching function.

Even if the server uses a UPS, the device doesn't guarantee the security of the cached writes. Many types of system failures can occur that a UPS doesn't address. For example, a memory parity error, an operating system (OS) trap, or a hardware glitch that causes a system reset can produce an uncontrolled system interruption. A memory failure in the hardware write cache can also result in the loss of vital log information.

Another possible problem related to a write-caching controller can occur at system shutdown. It's not uncommon to *cycle* the OS or restart the system during configuration changes. Even if a careful operator follows the OS recommendation to wait until all storage activity ceases before restarting the system, cached writes can still be present in the controller. When the `Ctrl`+`Alt`+`Del` key combination is pressed, or a hardware reset button is pressed, cached writes can be discarded, potentially damaging the database.

It's possible to design a hardware write cache that takes into account all possible causes of discarding dirty cache data, which makes it safe for use by a database server. Some of these design features include intercepting the RST (reset) bus signal to avoid uncontrolled reset of the caching controller, on-board battery backup, and mirrored or error checking and correcting (ECC) memory. Check with your hardware vendor to ensure that the write cache includes these and any other features necessary to avoid data loss.
