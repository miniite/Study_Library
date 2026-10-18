---
id: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services/16_demo_storage_account_and_blob"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services"
tools: ["Azure"]
source: "https://youtu.be/EDE7auxyeX8?t=673"
license: "Microsoft AZ-900 training videos (c) Microsoft - personal study notes and screenshots, do not redistribute"
---

# Demo - Create a Storage Account and Blob

[↑ Azure Architecture and Services](<_index.md>) · [AZ-900 hub](<../_index.md>) · [← Storage Services and Access Tiers](<15_storage_services_and_access_tiers.md>) · [Azure Migrate Data Box and File Transfer Tools →](<17_migration_and_file_transfer_tools.md>)

<!-- explainer:start -->
> Portal walkthrough: create a storage account, upload a blob, share it with a SAS token and set lifecycle rules.
>
> From the Microsoft AZ-900 video "Azure storage and identity" ([11:13-20:26](https://youtu.be/EDE7auxyeX8?t=673)); notes written for study, screenshots taken from the video.
<!-- explainer:end -->

## Create the account

1. **Basics:** subscription/resource group, a **globally unique** storage account name, region, preferred storage type (Gen2 for most, or files only), performance (**Standard** for most; **Premium** for block blobs/file shares/page blobs needing high transaction rates and very low latency), redundancy (LRS/GRS/ZRS/GZRS, and optionally read access to the secondary region).
2. **Advanced/security:** protocols, hierarchical namespace, cross-tenant replication, access tier (Hot/Cool/Cold). **Anonymous access is off by default** - enable it at account level if you want public containers.
3. **Networking:** public access, disable it, or use a **private endpoint** to isolate the account.
4. **Data protection:** **soft delete** (kept N days, e.g. 7 to 14), blob versioning, change-feed versioning.
5. **Encryption:** Microsoft-managed keys or **customer-managed keys** (bring your own Key Vault). Add tags, then Create (a template is available to redeploy).

## Work with it

- The account shows resource group, location, primary/secondary location; left menu has **containers, file shares, queues, tables**, and settings (redundancy can be changed later).
- Create a **container** (private access by default) and upload an image as a blob.
- To share a private blob securely generate a **SAS (shared access signature)**: choose permissions, start and expiry time, then use the SAS URL/token - access is time-limited and permission-limited.
- **Lifecycle management** rules move blobs between tiers automatically, e.g. modified > 90 days to Cold, > 180 days to Archive (and delete later) to save cost.

## Check yourself

1. Which setting lets you share a private blob for a limited time? *(SAS token)*
2. Is anonymous blob access on or off by default? *(off)*
3. What automates moving blobs to cheaper tiers? *(lifecycle management rules)*

## Slides and screenshots (41)

**[11:20](https://youtu.be/EDE7auxyeX8?t=680)**

![Demo - Create a Storage Account and Blob 11:20](<../_media/v4_012_11m20s.jpg>)

**[11:54](https://youtu.be/EDE7auxyeX8?t=714)**

![Demo - Create a Storage Account and Blob 11:54](<../_media/v4_013_11m54s.jpg>)

**[11:58](https://youtu.be/EDE7auxyeX8?t=718)**

![Demo - Create a Storage Account and Blob 11:58](<../_media/v4_014_11m58s.jpg>)

**[12:02](https://youtu.be/EDE7auxyeX8?t=722)**

![Demo - Create a Storage Account and Blob 12:02](<../_media/v4_015_12m02s.jpg>)

**[12:14](https://youtu.be/EDE7auxyeX8?t=734)**

![Demo - Create a Storage Account and Blob 12:14](<../_media/v4_016_12m14s.jpg>)

**[12:20](https://youtu.be/EDE7auxyeX8?t=740)**

![Demo - Create a Storage Account and Blob 12:20](<../_media/v4_017_12m20s.jpg>)

**[12:30](https://youtu.be/EDE7auxyeX8?t=750)**

![Demo - Create a Storage Account and Blob 12:30](<../_media/v4_018_12m30s.jpg>)

**[12:40](https://youtu.be/EDE7auxyeX8?t=760)**

![Demo - Create a Storage Account and Blob 12:40](<../_media/v4_019_12m40s.jpg>)

**[12:52](https://youtu.be/EDE7auxyeX8?t=772)**

![Demo - Create a Storage Account and Blob 12:52](<../_media/v4_020_12m52s.jpg>)

**[13:18](https://youtu.be/EDE7auxyeX8?t=798)**

![Demo - Create a Storage Account and Blob 13:18](<../_media/v4_021_13m18s.jpg>)

**[13:32](https://youtu.be/EDE7auxyeX8?t=812)**

![Demo - Create a Storage Account and Blob 13:32](<../_media/v4_022_13m32s.jpg>)

**[13:42](https://youtu.be/EDE7auxyeX8?t=822)**

![Demo - Create a Storage Account and Blob 13:42](<../_media/v4_023_13m42s.jpg>)

**[13:50](https://youtu.be/EDE7auxyeX8?t=830)**

![Demo - Create a Storage Account and Blob 13:50](<../_media/v4_024_13m50s.jpg>)

**[14:00](https://youtu.be/EDE7auxyeX8?t=840)**

![Demo - Create a Storage Account and Blob 14:00](<../_media/v4_025_14m00s.jpg>)

**[14:16](https://youtu.be/EDE7auxyeX8?t=856)**

![Demo - Create a Storage Account and Blob 14:16](<../_media/v4_026_14m16s.jpg>)

**[14:22](https://youtu.be/EDE7auxyeX8?t=862)**

![Demo - Create a Storage Account and Blob 14:22](<../_media/v4_027_14m22s.jpg>)

**[14:30](https://youtu.be/EDE7auxyeX8?t=870)**

![Demo - Create a Storage Account and Blob 14:30](<../_media/v4_028_14m30s.jpg>)

**[14:36](https://youtu.be/EDE7auxyeX8?t=876)**

![Demo - Create a Storage Account and Blob 14:36](<../_media/v4_029_14m36s.jpg>)

**[14:44](https://youtu.be/EDE7auxyeX8?t=884)**

![Demo - Create a Storage Account and Blob 14:44](<../_media/v4_030_14m44s.jpg>)

**[14:50](https://youtu.be/EDE7auxyeX8?t=890)**

![Demo - Create a Storage Account and Blob 14:50](<../_media/v4_031_14m50s.jpg>)

**[14:58](https://youtu.be/EDE7auxyeX8?t=898)**

![Demo - Create a Storage Account and Blob 14:58](<../_media/v4_032_14m58s.jpg>)

**[15:04](https://youtu.be/EDE7auxyeX8?t=904)**

![Demo - Create a Storage Account and Blob 15:04](<../_media/v4_033_15m04s.jpg>)

**[15:12](https://youtu.be/EDE7auxyeX8?t=912)**

![Demo - Create a Storage Account and Blob 15:12](<../_media/v4_034_15m12s.jpg>)

**[15:26](https://youtu.be/EDE7auxyeX8?t=926)**

![Demo - Create a Storage Account and Blob 15:26](<../_media/v4_035_15m26s.jpg>)

**[15:32](https://youtu.be/EDE7auxyeX8?t=932)**

![Demo - Create a Storage Account and Blob 15:32](<../_media/v4_036_15m32s.jpg>)

**[15:44](https://youtu.be/EDE7auxyeX8?t=944)**

![Demo - Create a Storage Account and Blob 15:44](<../_media/v4_037_15m44s.jpg>)

**[16:12](https://youtu.be/EDE7auxyeX8?t=972)**

![Demo - Create a Storage Account and Blob 16:12](<../_media/v4_038_16m12s.jpg>)

**[16:18](https://youtu.be/EDE7auxyeX8?t=978)**

![Demo - Create a Storage Account and Blob 16:18](<../_media/v4_039_16m18s.jpg>)

**[16:40](https://youtu.be/EDE7auxyeX8?t=1000)**

![Demo - Create a Storage Account and Blob 16:40](<../_media/v4_040_16m40s.jpg>)

**[16:48](https://youtu.be/EDE7auxyeX8?t=1008)**

![Demo - Create a Storage Account and Blob 16:48](<../_media/v4_041_16m48s.jpg>)

**[17:00](https://youtu.be/EDE7auxyeX8?t=1020)**

![Demo - Create a Storage Account and Blob 17:00](<../_media/v4_042_17m00s.jpg>)

**[17:40](https://youtu.be/EDE7auxyeX8?t=1060)**

![Demo - Create a Storage Account and Blob 17:40](<../_media/v4_043_17m40s.jpg>)

**[18:02](https://youtu.be/EDE7auxyeX8?t=1082)**

![Demo - Create a Storage Account and Blob 18:02](<../_media/v4_044_18m02s.jpg>)

**[18:14](https://youtu.be/EDE7auxyeX8?t=1094)**

![Demo - Create a Storage Account and Blob 18:14](<../_media/v4_045_18m14s.jpg>)

**[18:44](https://youtu.be/EDE7auxyeX8?t=1124)**

![Demo - Create a Storage Account and Blob 18:44](<../_media/v4_046_18m44s.jpg>)

**[19:18](https://youtu.be/EDE7auxyeX8?t=1158)**

![Demo - Create a Storage Account and Blob 19:18](<../_media/v4_047_19m18s.jpg>)

**[19:28](https://youtu.be/EDE7auxyeX8?t=1168)**

![Demo - Create a Storage Account and Blob 19:28](<../_media/v4_048_19m28s.jpg>)

**[19:46](https://youtu.be/EDE7auxyeX8?t=1186)**

![Demo - Create a Storage Account and Blob 19:46](<../_media/v4_049_19m46s.jpg>)

**[19:54](https://youtu.be/EDE7auxyeX8?t=1194)**

![Demo - Create a Storage Account and Blob 19:54](<../_media/v4_050_19m54s.jpg>)

**[20:04](https://youtu.be/EDE7auxyeX8?t=1204)**

![Demo - Create a Storage Account and Blob 20:04](<../_media/v4_051_20m04s.jpg>)

**[20:24](https://youtu.be/EDE7auxyeX8?t=1224)**

![Demo - Create a Storage Account and Blob 20:24](<../_media/v4_052_20m24s.jpg>)
