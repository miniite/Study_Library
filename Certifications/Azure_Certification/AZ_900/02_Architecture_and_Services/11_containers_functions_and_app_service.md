---
id: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services/11_containers_functions_and_app_service"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services"
tools: ["Azure"]
source: "https://youtu.be/OWmC6K1O6lo?t=2540"
license: "Microsoft AZ-900 training videos (c) Microsoft - personal study notes and screenshots, do not redistribute"
---

# Containers Functions and App Service

[↑ Azure Architecture and Services](<_index.md>) · [AZ-900 hub](<../_index.md>) · [← Scale Sets Availability Sets and Azure Virtual Desktop](<10_scale_sets_availability_sets_and_virtual_desktop.md>) · [Virtual Networks Peering and Network Security Groups →](<12_virtual_networks_peering_and_nsg.md>)

<!-- explainer:start -->
> Compare Azure Container Instances, Container Apps, AKS, Azure Functions and App Service with VMs.
>
> From the Microsoft AZ-900 video "Azure architecture and networking" ([42:20-48:30](https://youtu.be/OWmC6K1O6lo?t=2540)); notes written for study, screenshots taken from the video.
<!-- explainer:end -->

## Why containers

A VM runs one OS per VM and needs hardware-like sizing. **Containers** let multiple instances of an application run on one host and are isolated and scalable.

| Service | Model | Idea |
|---|---|---|
| **Azure Container Instances (ACI)** | PaaS | Fastest, easiest way to run a container - no VM management; you deploy, Azure launches it |
| **Azure Container Apps** | Serverless | Fully managed environment for microservices and containerized apps; any runtime/programming model; no orchestrator to manage |
| **Azure Kubernetes Service (AKS)** | Managed Kubernetes | Quickest path to cloud-native apps; built-in pipelines, security; Azure handles health monitoring and maintenance of the managed cluster |

## Compare compute options

- **Virtual machine** - cloud server (Windows/Linux), full OS package; typically for **migrating** to the cloud.
- **Virtual desktop** - Windows cloud desktop, can support multiple users; connects users to desktop apps.
- **Containers** - environment for microservices, sit on one OS of the host; for **scalability**.

Deploy from GitHub, Azure DevOps or any Git repo for continuous deployment.

## Azure Functions

**Event-driven, serverless** compute: you care only about the code. An event (REST request, timer, message from another Azure service) triggers a short function (seconds or less); resources are **deallocated after execution** and it **scales automatically**. Use when you do not want to manage VMs or containers.

## Azure App Service

Host **web apps, RESTful APIs and mobile backends** over HTTP. Supports .NET, .NET Core, Java, Ruby, Node.js, PHP, Python on Windows and Linux. Built-in security, load balancing, autoscaling and automated management; DevOps support with continuous deployment from Azure DevOps, GitHub, Docker Hub.

## Check yourself

1. Which service is serverless and runs code in response to an event? *(Azure Functions)*
2. Which is the managed Kubernetes service? *(AKS)*
3. Where would you host a REST API without managing servers? *(App Service)*

## Slides and screenshots (7)

**[42:28](https://youtu.be/OWmC6K1O6lo?t=2548)**

![Containers Functions and App Service 42:28](<../_media/v3_090_42m28s.jpg>)

**[42:50](https://youtu.be/OWmC6K1O6lo?t=2570)**

![Containers Functions and App Service 42:50](<../_media/v3_091_42m50s.jpg>)

**[45:02](https://youtu.be/OWmC6K1O6lo?t=2702)**

![Containers Functions and App Service 45:02](<../_media/v3_092_45m02s.jpg>)

**[46:42](https://youtu.be/OWmC6K1O6lo?t=2802)**

![Containers Functions and App Service 46:42](<../_media/v3_093_46m42s.jpg>)

**[46:56](https://youtu.be/OWmC6K1O6lo?t=2816)**

![Containers Functions and App Service 46:56](<../_media/v3_094_46m56s.jpg>)

**[47:04](https://youtu.be/OWmC6K1O6lo?t=2824)**

![Containers Functions and App Service 47:04](<../_media/v3_095_47m04s.jpg>)

**[48:10](https://youtu.be/OWmC6K1O6lo?t=2890)**

![Containers Functions and App Service 48:10](<../_media/v3_096_48m10s.jpg>)
