# Security information and event management (SIEM)

## Overview

A security information and event management (SIEM) system collects data from across the network and brings it under one roof, so it can be analysed as a whole. When suspicious activity is confirmed, a quarantine isolates the affected system to stop the threat spreading.

> **Analogy:** A control room with screens from every camera, alarm, and door sensor in the building. The control room connects the dots, so one person's unusual actions across several doors are spotted as one pattern.

## How a SIEM Works

1. **Collect:** Connects to network devices and gathers their log files and alerts
2. **Aggregate:** Brings all of the data into one central place
3. **Correlate:** Links related events, so activity from one user across several systems is recognised as one pattern
4. **Alert:** Raises notifications when a pattern matches a rule or looks unusual

> [!IMPORTANT]
> **Exam clue:** A SIEM centralises and correlates logs. It does not act on threats by itself. That is the job of a response measure, such as quarantine.

## Tuning Alerts

A SIEM receives warnings and alerts from many sources, so it can generate large volumes of noise. Tuning adjusts rules and thresholds so that staff focus on alerts worth investigating.

- **False positives:** Alerts for harmless activity, which should be tuned down
- **False negatives:** Real threats that go unnoticed, which should be tuned up

## Quarantine

Quarantine isolates a suspicious system by removing its access to the network. This stops malware or malicious activity from spreading to other hosts, while the system is investigated.

> **Analogy:** Pulling the plug on an infected appliance, so the fault cannot spread to the rest of the house, until an engineer can look at it.

> [!WARNING]
> **Trade off:** Quarantine protects the network, but the affected user or service loses access. Plan how the isolation will be communicated and how the system will be restored.
