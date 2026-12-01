# Security Technologies

## Overview

These technologies control what users and devices can reach, and who or what is allowed onto the network. They fall into three groups: web and DNS filtering, policy enforcement on endpoints, and network access control.

## Web and DNS Filtering

Web filtering stops users from reaching harmful or unwanted sites.

| Technique | How it works |
|---|---|
| **Central proxy** | Users' web requests pass through a proxy, which will not fetch pages on its block list |
| **URL scanning** | Checks the address for suspicious keywords before the page is requested |
| **IP reputation block lists** | Blocks addresses that other organizations or services have reported as suspicious |
| **DNS filtering** | Blocks the lookup itself, so the site never returns an address to the user |

> **Analogy:** A proxy is a receptionist who refuses to fetch a parcel from a blacklisted address. DNS filtering is a directory that simply has no listing for the blocked site.

Pi-hole is a common example of DNS filtering. It keeps a list of domains linked to advertising and blocks requests to them.

## Policy Enforcement on Endpoints

- **Group policy (Windows):** Specifies what is and is not allowed on a system, across many devices at once
- **Mandatory access control:** Processes cannot run their normal operations without approval to access data, and users cannot log in unless set criteria are met

> [!IMPORTANT]
> **Exam clue:** Enforcement that is set centrally and cannot be changed by users points to mandatory access control.

## Network Access Control (NAC)

Network access control decides whether a device can join the network at all. The main standards are 802.1X, EAP, and RADIUS.

### 802.1X

802.1X is an IEEE standard for port based network access. A device must authenticate before the switch or access point grants it network access.

> **Memory aid:** Think of the X as a closed gate. "You shall not pass" until authentication succeeds.

### EAP (Extensible Authentication Protocol)

EAP is the framework that defines how authentication is carried out. It is not a single method, so different methods plug into it.

| Method | Key point |
|---|---|
| **EAP-TLS** | Uses certificates on both the client and the server, and is very strong |
| **PEAP** | Protected EAP. Creates a secure TLS tunnel, then authenticates the user inside it, usually with a password |
| **EAP-FAST** | Designed to be flexible and secure for environments where certificates are hard to deploy |

> [!IMPORTANT]
> **Exam clue:** EAP is the framework. EAP-TLS, PEAP, and EAP-FAST are the methods that sit inside it. 802.1X is the wider standard that uses EAP.

### RADIUS

RADIUS (Remote Authentication Dial-In User Service) is the AAA server that checks credentials. On the exam, the network device that forwards authentication requests is called the RADIUS client, even if it is described as an EAP client.

> **Analogy:** The network switch is a door attendant who asks for ID. RADIUS is the records office that checks whether the ID is valid.

### Network Access Control Agents

NAC can check device health before granting access, such as whether it is up to date or has security software running.

- **Agent based:** A small program on the device reports its status and must be running to vouch for access
- **Agentless:** The network scans the device without installing software on it

## User Behaviour Analytics (UBA)

UBA establishes what normal activity looks like for each user, then flags deviations, such as a user accessing files at unusual hours or in unusual volumes. The organization can respond to the flagged behaviour.

> **Analogy:** A bank that notices a card suddenly being used in another country at 3 AM and blocks the transaction.
