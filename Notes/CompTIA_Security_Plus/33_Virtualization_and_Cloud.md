# Virtualization and Cloud

## Overview

Modern organizations rely on virtualization and cloud services rather than dedicated physical hardware. Automation and orchestration keep these environments consistent and manageable at scale.

## Virtualization

Virtualization uses one physical computer to run several virtual machines (VMs), each with its own operating system. The hardware is still physical, but the software makes it behave like many separate machines.

> **Analogy:** An apartment building. One structure holds many separate homes, each with its own occupants and locks, but they share the same foundations.

- **Hypervisor:** The software that runs and manages virtual machines
- **Software-defined networking (SDN):** Network control is managed in software, so changes can be made without physical rewiring
- **Containerization:** Applications run in isolated containers that share the host's operating system, so one container consuming resources does not take down the rest

### Virtualization Risks

- **VM sprawl:** Virtual machines multiply because they are easy to create, and the cost of managing each one is not planned for
- **VM escape:** An attacker breaks out of a virtual machine and gains access to the hypervisor or other virtual machines on the same host

> [!IMPORTANT]
> **Exam clue:** VM sprawl is an management and cost problem caused by too many VMs. VM escape is a security breach where an attacker crosses the isolation boundary.

## Serverless and Cloud Services

Serverless architecture means no single server is relied upon. The provider runs the code on demand, and the organization does not manage the underlying servers.

## Cloud Service Models

| Model | What the provider supplies | What you manage |
|---|---|---|
| **SaaS** (Software as a Service) | The complete application | Your data and user access |
| **PaaS** (Platform as a Service) | The platform, such as a web server or database server | Your application code and data |
| **IaaS** (Infrastructure as a Service) | Hardware and the virtualization layer | The operating system and everything above it |

> **Analogy:** SaaS is eating at a restaurant. PaaS is renting a fully equipped kitchen. IaaS is renting an empty kitchen space, where you bring the appliances and the recipes.

> [!IMPORTANT]
> **Exam clue:** "Infrastructure" means hardware as a service, so IaaS includes the operating system and everything above it as your responsibility.

## Shared Responsibility

The cloud responsibility matrix sets out who secures what. The provider secures the underlying infrastructure, while the customer secures its data, identities, and configurations. The split moves depending on the model: more responsibility sits with you under IaaS than under SaaS.

## Cloud Deployment Models

| Model | Who runs it | Typical use |
|---|---|---|
| **Public cloud** | A cloud provider, shared by many customers | General business and web services |
| **Private cloud** | One organization, for its own use only | Organizations with strict control needs |
| **Hybrid cloud** | A mix of private and public cloud, connected together | Keeping sensitive data private while using public services |
| **Community cloud** | Several organizations with shared needs | A group of similar organizations, such as government or research bodies |

> **Analogy:** Public cloud is a hotel, where many guests share the building. Private cloud is owning your own house. Community cloud is a shared house for a group of friends with common interests.

## Connectivity and Secure Access

- **SD-WAN (Software-defined WAN):** Chooses the best and most capable route across available WAN links, managed centrally in software
- **SSE (Secure Service Edge):** Delivers security services from the cloud, including firewall as a service (FWaaS), zero trust access (ZTA), secure web gateway (SWG), and cloud access security broker (CASB)
- **SASE (Secure Access Service Edge):** Combines SSE with SD-WAN connectivity into one cloud delivered service

> [!WARNING]
> **Exam clue:** SASE is the combination of SSE and connectivity, such as SD-WAN. Do not confuse it with SSE alone.

## Orchestration and Automation

Orchestration and automation use scripts and automated programs to carry out tasks. They multiply the effective workforce, because one well built automation can perform the same task on many systems at once.

- **Consistency:** The same actions are carried out in the same way on every system, reducing human error
- **Scale:** Tasks that would take many staff can be handled by one automated process
- **Complexity:** Building effective automation requires a clear understanding of every system and how they connect

> **Analogy:** An assembly line. Each machine repeats its task identically, but someone must design the line and understand how every stage connects.
