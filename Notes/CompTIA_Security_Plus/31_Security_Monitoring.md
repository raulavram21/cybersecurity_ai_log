# Security Monitoring

## Overview

Security monitoring means keeping watch over systems, applications, and the infrastructure that connects them, so that suspicious activity is spotted early and documented. It combines log collection, vulnerability scanning, device health checks, and traffic analysis.

> **Analogy:** A security desk with CCTV across the building. Each camera covers a different area, and the desk reviews the footage and records what happened.

## What Gets Monitored

- **Logs:** Firewalls, endpoints, operating systems, intrusion detection and prevention systems, and network devices
- **Metadata:** Data about data, such as who created a file and when
- **Vulnerability scans:** Regular checks for known weaknesses in systems
- **Automated reports:** Summaries of the overall health of the system

## Alerting and Documentation

Alerts notify staff when monitoring finds something unusual. Findings should also be documented, so that past events can be reviewed later.

Reporting is a detective control, because it records what has happened and helps you find out after the fact.

> [!IMPORTANT]
> **Exam clue:** Logs and reports are detective controls. They reveal what happened, rather than stopping it.

## Sharing Threat Information

SCAP (Security Content Automation Protocol) is the standard format used to share security information between organizations. Partners can ingest that data into their own security tools and watch for the same activity.

> [!NOTE]
> **Exam focus:** You do not need to memorise every detail of SCAP for the exam, but know that it is the format for exchanging security information.

## SNMP

SNMP (Simple Network Management Protocol) is used to query the health of network devices, such as access points, switches, and routers. Each device stores its status in a management information base (MIB).

- **Polling:** The management system asks the device for its status
- **Traps:** The device sends an unprompted alert when something needs attention, rather than waiting to be queried

> **Analogy:** Polling is checking on a patient at scheduled rounds. A trap is the patient pressing the call button in an emergency.

## Traffic Analysis

- **Packet capture:** Records every packet on the network in full. It gives complete detail, but uses large amounts of storage
- **NetFlow:** Developed by Cisco. Records a summary of each flow, showing which hosts communicated, when, and how much data moved. It is far more efficient than storing every packet

> **Analogy:** Packet capture is recording every phone call word for word. NetFlow is the phone bill, showing who called whom, when, and for how long.
