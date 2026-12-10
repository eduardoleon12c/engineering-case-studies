# ENG-001 — Distributed Infrastructure Monitoring System

> Professional case study · Technical leadership · Network and systems integration

## Overview

I led a five-member team in the design, integration and delivery of a centralized monitoring platform for distributed, multi-vendor data center infrastructure. By the end of my participation, 20 sites had been integrated. The platform reached production and was used primarily by a Network Operations Center (NOC).

| Dimension | Outcome |
| --- | --- |
| Integrated sites | 20 |
| Team members under my leadership | 5 |
| Delivery | Production |
| Primary users | NOC operators |

These figures are based on my retrospective account, not independently audited operational metrics.

## Engineering challenge

The customer needed a unified view of heterogeneous equipment instead of relying on manufacturer-specific interfaces. Site configurations varied, requiring a repeatable approach to connectivity, device registration and telemetry interpretation.

## My contribution

- Defined the overall architecture, technology stack and connectivity strategy.
- Designed site addressing and remote network connectivity.
- Configured cloud infrastructure and participated in on-site device integration.
- Contributed to the Python monitoring service alongside the development team.
- Coordinated two frontend and three backend team members.
- Translated customer requirements into technical tasks and presented incremental results to non-technical stakeholders.

## Network architecture

![Conceptual network topology](architecture/network-topology.svg)

Dedicated monitoring networks used non-overlapping site subnets and centralized VPN connectivity. SNMP supported remote acquisition from compatible equipment, while MQTT supported device-originated telemetry. The precise MQTT transport path is not represented in the diagram.

## Software architecture

![Conceptual software architecture](architecture/system-architecture.svg)

Python and Node.js services supported monitoring and administration, with a React interface. Firestore maintained administrative records and PostgreSQL supported alert persistence and historical telemetry according to the project account. The original application services shared one Linux cloud instance.

**Technology focus:** Google Cloud, Linux, VPN, SNMP, MQTT, Python, Flask, Node.js, React, Firestore and PostgreSQL.

## Engineering decisions

| Decision | Rationale | Trade-off |
| --- | --- | --- |
| Unique site subnets | Repeatable remote addressing | Requires coordinated IP planning |
| Separate application services | Distinct monitoring and administrative responsibilities | Shared compute failure domain remained |
| Document and relational storage | Different administrative and telemetry access patterns | Additional database operations and maintenance |
| Vendor-specific telemetry mapping | Consistent interpretation of heterogeneous measurements | Device-specific integration effort |

## Visual evidence

The following anonymized screenshots document selected
features of the original monitoring platform.

### Multi-vendor device inventory

![Site device inventory](assets/screenshots/device-inventory.jpg)

*Figure 3 — Centralized site-level inventory displaying
DVRs, UPS equipment and connected IoT devices.*

### Operational alert management

![Operational alert management](assets/screenshots/alert-management.jpg)

*Figure 4 — Operational alert interface displaying
device disconnections, unexpected shutdowns,
UPS battery usage and event occurrence counters.*

### Historical alert reporting

![Historical alert reporting](assets/screenshots/alert-reporting.jpg)

*Figure 5 — Historical alert reporting interface
with date-based filtering and report export controls.*

### Evidence scope

These screenshots represent selected features of
the historical implementation. Sensitive identifiers
have been removed for publication.

The images illustrate application capabilities
rather than independently verified production
performance metrics.

## Troubleshooting and validation

Integration involved local and remote connectivity checks, protocol-level diagnostics, physical measurement comparisons and controlled equipment-state transitions. Incremental demonstrations and technical documentation supported customer acceptance.

One important lesson from production troubleshooting was to investigate changes since the last known working state early, using logs, network observations and device behavior to guide diagnosis.

## Results

The delivered platform consolidated infrastructure monitoring, device information and operational alerts for the NOC. The scope expanded from approximately 17 to 20 integrated sites during my participation. No quantified cost savings, uptime improvement or incident response improvement is claimed.

## Lessons and future evolution

This project strengthened my skills in network architecture, cloud infrastructure, heterogeneous device integration and customer-facing technical leadership.

For a future independent redesign, I would evaluate containerized workloads, redundant connectivity and compute, infrastructure as code, stronger protocol security, relational administrative data and service observability. These are proposed improvements, not features of the historical production deployment.

## Evidence and scope

This is a retrospective account. The diagrams are simplified reconstructions rather than original deployment drawings. A partial historical source snapshot supports the Flask, SNMP, Firestore and PostgreSQL alert-processing implementation; it does not establish the exact production revision or verify all services. Original source code, installation media, customer identifiers and detailed internal configurations are not included.

[Back to case studies](../../README.md)
