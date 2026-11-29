# System Hardening and Endpoint Security

## Overview

System hardening makes systems resilient by reducing what an attacker can use. An endpoint is any device where users interact with data, from desktops and laptops to servers. Hardening combines endpoint protection tools, encryption, integrity monitoring, and secure baselines.

> **Analogy:** Hardening is locking every window, removing spare keys, and keeping the building's layout the same, so any change stands out immediately.

## Endpoint Protection Tools

| Tool | Purpose |
|---|---|
| **Antivirus** | Detects and removes known malware |
| **Endpoint detection and response (EDR)** | Monitors endpoint activity continuously, to detect and respond to suspicious behaviour |
| **Data loss prevention (DLP)** | Stops sensitive data, such as confidential project files, from leaving the organization |

> [!IMPORTANT]
> **Exam clue:** Antivirus works on known threats. EDR monitors behaviour and responds to threats. DLP focuses on preventing data from leaving the organization.

## Encryption

- **Full disk encryption:** Encrypts all data on the drive. Data is encrypted as it is written to the drive and decrypted as it is read, using a key
- **Self-encrypting drives (SEDs):** A hardware solution where the drive performs the encryption itself, rather than relying on the operating system

> **Analogy:** Full disk encryption is a safe that locks everything you put inside it. A self-encrypting drive is a safe built into the wall, so the lock works regardless of the software around it.

## File Integrity Monitoring

File integrity monitoring tracks changes to files on a system. It compares current file hashes with known good values, so any unexpected change is flagged.

> [!WARNING]
> **Hashing and integrity:** Whenever integrity is the topic, think of hashing. A changed file produces a different hash, which reveals the change.

## Secure Baselines

A secure baseline is a standard, hardened configuration that every new system is built to, and then maintained against.

- **Disable unnecessary services and ports:** Remove software and close ports that are not needed. A standard workstation rarely needs ports 80 and 443 open
- **Use secure protocols:** Prefer encrypted protocols over plaintext ones
- **Block list:** Specify applications that must not run on the system
- **Deploy to new systems:** Every new device starts from the same baseline
- **Maintain the baseline:** Keep systems matching the baseline over time, so drift is detected and corrected

> **Analogy:** A standard recipe that every kitchen follows, so every dish comes out the same and any deviation is obvious.

## Extra Context (Beyond the Video)

- **Benchmarks:** Organizations often base baselines on published guides, such as those from the Center for Internet Security (CIS)
- **Group policy:** In Windows environments, group policy can enforce baseline settings across many devices at once
