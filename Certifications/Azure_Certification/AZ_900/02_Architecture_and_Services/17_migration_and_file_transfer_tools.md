---
id: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services/17_migration_and_file_transfer_tools"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services"
tools: ["Azure"]
source: "https://youtu.be/EDE7auxyeX8?t=1226"
license: "Microsoft AZ-900 training videos (c) Microsoft - personal study notes and screenshots, do not redistribute"
---

# Azure Migrate Data Box and File Transfer Tools

[↑ Azure Architecture and Services](<_index.md>) · [AZ-900 hub](<../_index.md>) · [← Demo - Create a Storage Account and Blob](<16_demo_storage_account_and_blob.md>) · [Microsoft Entra ID Authentication and MFA →](<18_entra_id_and_authentication.md>)

<!-- explainer:start -->
> Azure Migrate, Azure Data Box, AzCopy, Azure Storage Explorer and Azure File Sync - which tool for which migration.
>
> From the Microsoft AZ-900 video "Azure storage and identity" ([20:26-26:00](https://youtu.be/EDE7auxyeX8?t=1226)); notes written for study, screenshots taken from the video.
<!-- explainer:end -->

## Large-scale migration

- **Azure Migrate** - central hub to discover, assess, resize, migrate and track on-premises infrastructure, data and applications; integrates other Azure services and third-party (ISV) tools; one portal to start, run and track migration.
- **Azure Data Box** - **physical** device (up to **80 TB**) shipped to you for fast, low-cost transfer of large volumes; order in the portal, set up with a local UI, copy data, ship back; managed from the portal. Import **and** export. Ideal for **more than 40 TB** or when network connectivity is limited/unavailable; one-time, periodic or bulk-then-periodic.

## Moving files and small groups of files

| Tool | What it is |
|---|---|
| **AzCopy** | Command-line utility to upload, download, copy between storage accounts and sync; can move files between clouds |
| **Azure Storage Explorer** | Standalone GUI app (Windows, macOS, Linux) to manage blobs/files; uses AzCopy under the hood |
| **Azure File Sync** | Centralizes shared folders in Azure Files while keeping a Windows file server's performance/compatibility; install on an on-premises Windows server; supports multiple caches anywhere, quick server replacement, and **cloud tiering** (hot files local, cold files in the cloud) |

## Check yourself

1. Best option to move 60 TB with poor connectivity? *(Azure Data Box)*
2. Which tool is CLI-based for copying blobs? *(AzCopy)*
3. Which tool does cloud tiering of file servers? *(Azure File Sync)*

## Slides and screenshots (2)

**[21:50](https://youtu.be/EDE7auxyeX8?t=1310)**

![Azure Migrate Data Box and File Transfer Tools 21:50](<../_media/v4_053_21m50s.jpg>)

**[23:24](https://youtu.be/EDE7auxyeX8?t=1404)**

![Azure Migrate Data Box and File Transfer Tools 23:24](<../_media/v4_054_23m24s.jpg>)
