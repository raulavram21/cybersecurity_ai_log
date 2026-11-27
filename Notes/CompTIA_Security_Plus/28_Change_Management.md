# Change Management

## Overview

Change management is a controlled process for making changes to systems, software, and configurations. It is an exam topic that connects to version control, and it reduces the risk that a change breaks something or opens a security gap.

> **Analogy:** A pilot does not change the aircraft's systems mid flight without a checklist, a record of what was changed, and a way back to the previous setup if something goes wrong.

## Version Control

Version control tracks changes from one version of software to the next, or from one patch to the next. It records:

- What changed
- Who made the change
- When it was made
- Why it was made

Version control makes it possible to compare versions, audit activity, and return to an earlier state.

## Before a Change

- **Impact analysis:** Identify what else the change affects, such as dependent processes, users, and integrations
- **Allow lists and deny lists:** Changes to these can have knock on effects on other processes, so test them first
- **Restricted activities:** Check whether the change affects policies that limit what users can do, such as blocking job search sites
- **Legacy applications:** Consider the effect on older applications the business still depends on

> [!IMPORTANT]
> **Exam clue:** Impact analysis comes before implementation. Ask what a change will affect before making it.

## Rollback Plan

Before implementing a change, make sure there is a safe place to return to. A rollback plan defines how to restore the previous state, usually from a verified backup or a stored earlier version.

> **Analogy:** Before repainting a room, you take a photo of how it looks, so you can restore it if the new colour is wrong.

## Restarts and Downtime

Consider the impact of restarting a system, service, or application. Ask whether the restart will interrupt users, break dependent services, or cause data loss, and schedule it for a maintenance window where possible.

## Extra Context (Beyond the Video)

- **Change request and approval:** A formal request describes the change, its reason, and its risks, and a change advisory board (CAB) or manager approves it
- **Testing:** The change is tested in a non production environment before it reaches live systems
- **Documentation:** The change, its outcome, and any issues are recorded so the process can be audited
