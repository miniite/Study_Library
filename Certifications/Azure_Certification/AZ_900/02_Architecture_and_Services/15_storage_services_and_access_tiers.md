---
id: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services/15_storage_services_and_access_tiers"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services"
tools: ["Azure"]
source: "https://youtu.be/EDE7auxyeX8?t=370"
license: "Microsoft AZ-900 training videos (c) Microsoft - personal study notes and screenshots, do not redistribute"
---

# Storage Services and Access Tiers

[↑ Azure Architecture and Services](<_index.md>) · [AZ-900 hub](<../_index.md>) · [← Storage Accounts and Redundancy](<14_storage_accounts_and_redundancy.md>) · [Demo - Create a Storage Account and Blob →](<16_demo_storage_account_and_blob.md>)

<!-- explainer:start -->
> Blob, Disk, Queue, Files and Table storage, plus Hot, Cool, Cold and Archive access tiers.
>
> From the Microsoft AZ-900 video "Azure storage and identity" ([06:10-11:13](https://youtu.be/EDE7auxyeX8?t=370)); notes written for study, screenshots taken from the video.
<!-- explainer:end -->

## Storage services

| Service | What it is | Typical use |
|---|---|---|
| **Blob storage** | Object storage for unstructured text/binary data | Large video/image data, constantly growing logs, thousands of parallel uploads, universally accessible over the internet |
| **Disk storage** (managed disks) | Block-level volumes managed by Azure for VMs, virtualized for resilience | VM disks - you only prepare the disk, Azure does the rest |
| **Queue storage** | Stores huge numbers of messages (millions, up to the account limit), HTTP/HTTPS authenticated | Backlog of work processed asynchronously |
| **Azure Files** | Fully managed shared file shares via **SMB** or **NFS**; cloud and on-premises can connect simultaneously | SMB: Windows, Linux, macOS; NFS: Linux, macOS |
| **Table storage** | Non-relational structured (NoSQL) key/attribute store, schemaless | User data, address books, device info, metadata |

Each service has a public endpoint (blob, Data Lake Storage Gen2, files, queue, table).

## Access tiers

| Tier | Use for | Minimum storage | Notes |
|---|---|---|---|
| **Hot** | Data used all the time (website images) | - | Fastest, highest storage cost |
| **Cool** | Infrequent access (invoices) | at least **30 days** | |
| **Cold** | Rarely accessed/modified | at least **90 days** | Cheaper to store, costs more to access |
| **Archive** | Long-term backups/compliance | (long term) | Lowest cost, **offline**: must be **rehydrated** to an online tier first, which can take **up to 15 hours** |

## Check yourself

1. Which service stores queue-style work messages? *(Queue storage)*
2. Which file protocols does Azure Files support? *(SMB and NFS)*
3. Why can't you read an archived blob immediately? *(it is offline; rehydrate first, up to ~15 hours)*

## Slides and screenshots (5)

**[06:10](https://youtu.be/EDE7auxyeX8?t=370)**

![Storage Services and Access Tiers 06:10](<../_media/v4_007_06m10s.jpg>)

**[06:14](https://youtu.be/EDE7auxyeX8?t=374)**

![Storage Services and Access Tiers 06:14](<../_media/v4_008_06m14s.jpg>)

**[06:28](https://youtu.be/EDE7auxyeX8?t=388)**

![Storage Services and Access Tiers 06:28](<../_media/v4_009_06m28s.jpg>)

**[09:14](https://youtu.be/EDE7auxyeX8?t=554)**

![Storage Services and Access Tiers 09:14](<../_media/v4_010_09m14s.jpg>)

**[09:40](https://youtu.be/EDE7auxyeX8?t=580)**

![Storage Services and Access Tiers 09:40](<../_media/v4_011_09m40s.jpg>)
