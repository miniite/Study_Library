---
id: "Certifications/Azure_Certification/AZ_900/03_Management_and_Governance/26_resource_locks"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/AZ_900/03_Management_and_Governance"
tools: ["Azure"]
source: "https://youtu.be/dHdvHqKCPHw?t=1225"
license: "Microsoft AZ-900 training videos (c) Microsoft - personal study notes and screenshots, do not redistribute"
---

# Resource Locks and the Locks Demo

[↑ Management and Governance](<_index.md>) · [AZ-900 hub](<../_index.md>) · [← Microsoft Purview and Azure Policy](<25_purview_and_azure_policy.md>) · [Service Trust Portal →](<27_service_trust_portal.md>)

<!-- explainer:start -->
> Delete and read-only resource locks, inheritance, and the portal demo showing locked resources failing to change.
>
> From the Microsoft AZ-900 video "Azure management and governance" ([20:25-25:00](https://youtu.be/dHdvHqKCPHw?t=1225)); notes written for study, screenshots taken from the video.
<!-- explainer:end -->

## Why locks

Even with RBAC, an authorized user can accidentally delete or change a critical resource. **Resource locks** prevent that. They apply to a resource, resource group or subscription and are **inherited** by everything below.

| Lock type | Authorized users can | Cannot |
|---|---|---|
| **Delete** (CanNotDelete) | Read and modify | Delete |
| **Read-only** | Read | Modify **or** delete |

## Demo

- On a VM: **Settings -> Locks -> Add**, name it (e.g. "notmodify"), choose **Read-only**. Trying to delete the VM, or to add a disk, now fails with a message that the lock must be removed first.
- On the resource **group**: add a **Delete** lock ("notdelete"); every resource inside inherits it, so deleting any of them fails until the lock is removed.
- To change or delete a locked resource you must first **remove the lock**.

## Check yourself

1. Which lock still allows edits? *(Delete lock)*
2. If you lock a resource group, are its resources locked? *(yes, inherited)*
3. Where do you find locks in the portal? *(Settings -> Locks of the resource, group or subscription)*

## Slides and screenshots (9)

**[21:56](https://youtu.be/dHdvHqKCPHw?t=1316)**

![Resource Locks and the Locks Demo 21:56](<../_media/v5_033_21m56s.jpg>)

**[22:04](https://youtu.be/dHdvHqKCPHw?t=1324)**

![Resource Locks and the Locks Demo 22:04](<../_media/v5_034_22m04s.jpg>)

**[22:16](https://youtu.be/dHdvHqKCPHw?t=1336)**

![Resource Locks and the Locks Demo 22:16](<../_media/v5_035_22m16s.jpg>)

**[22:24](https://youtu.be/dHdvHqKCPHw?t=1344)**

![Resource Locks and the Locks Demo 22:24](<../_media/v5_036_22m24s.jpg>)

**[22:40](https://youtu.be/dHdvHqKCPHw?t=1360)**

![Resource Locks and the Locks Demo 22:40](<../_media/v5_037_22m40s.jpg>)

**[23:06](https://youtu.be/dHdvHqKCPHw?t=1386)**

![Resource Locks and the Locks Demo 23:06](<../_media/v5_038_23m06s.jpg>)

**[23:14](https://youtu.be/dHdvHqKCPHw?t=1394)**

![Resource Locks and the Locks Demo 23:14](<../_media/v5_039_23m14s.jpg>)

**[23:40](https://youtu.be/dHdvHqKCPHw?t=1420)**

![Resource Locks and the Locks Demo 23:40](<../_media/v5_040_23m40s.jpg>)

**[24:32](https://youtu.be/dHdvHqKCPHw?t=1472)**

![Resource Locks and the Locks Demo 24:32](<../_media/v5_041_24m32s.jpg>)
