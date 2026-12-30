![Project ODIN development journal featuring a raven overlooking a network of watchtowers](images/odin-journal-cover.png)

# PROJECT ODIN | Development Journal

**Operational Defense and Intelligence Network**

*Observe. Analyze. Adapt. Defend.*

ODIN is my personal hands-on cybersecurity and AI learning project: a locally hosted intelligence assistant built on a Raspberry Pi 4 using Python, Linux and a local language model. My goal is to develop practical skills in system administration, security monitoring, networking and AI-assisted analysis while retaining human oversight.

## Hardware setup

![ODIN network cabinet](images/odin-hardware.jpeg)

*ODIN hardware setup, shown in an enhanced image.*

## Development operations

| Operation | Focus | Status |
|---|---|---|
| [Asgard](01-ASGARD/README.md) | Infrastructure and hardening | Complete |
| [Raven Oracle](02-RAVEN-ORACLE/README.md) | Local AI, memory and authorization | Complete |
| [Heimdall](03-HEIMDALL/README.md) | System and network intelligence | In progress |

## Troubleshooting notes

[What broke and what I changed during Operation Heimdall](03-HEIMDALL/README.md#lessons-learned) covers a missing database record, an AI briefing that contradicted the measurements and the socket spike that changed what I log.

## Explore the project

- [Skills and technologies](SKILLS.md)
- [ODIN process tree and current architecture](Diagrams/README.md)
- [Project visual overview](images/README.md)
- [Development roadmap](ROADMAP.md)

## Current capabilities

[Unattended hardware monitoring](03-HEIMDALL/README.md#unattended-hardware-monitoring) runs every five minutes on the Raspberry Pi. I verified that checks resumed after a reboot and tested alert escalation and database rollback with simulated readings.

Local AI conversation, persistent memory, controlled tool dispatch, audit logging, hardware telemetry, deterministic health assessment and AI briefings. The `/network` command asks for operator approval before reporting local interface status, visible sockets, TCP listener counts and cumulative traffic. The `/netassess` command compares visible TCP listeners with a baseline and asks separately before inspecting local AI processes. [See the authorization tests and listener investigation](03-HEIMDALL/README.md#testing-independent-permissions).

On the Raspberry Pi, `/history` retrieves saved SQLite assessments and `/changes` compares the latest two. [See the change detection tests](03-HEIMDALL/README.md#comparing-saved-assessments).

The [alert workflow](03-HEIMDALL/README.md#managing-alerts) links warnings to saved assessments and tracks acknowledgment and resolution separately.

## Security and scope

This is a learning prototype, not a production SOC or autonomous defense system. Hardware health does not establish cybersecurity status. This public journal intentionally excludes private source code, credentials, network identifiers and operational logs.

## Development approach

Build incrementally, test expected and failure behavior, document lessons learned, and preserve human control.
