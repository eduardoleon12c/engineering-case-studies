# ENG-002 — TeleFireGuardIA

> Academic case study · UAV systems integration · Telecommunications · UPIITA-IPN · 2025

## Overview

TeleFireGuardIA is a quadrotor-based prototype designed to support early wildfire monitoring in areas with limited connectivity. I designed, assembled and integrated the aircraft, wireless links, mission management software and ground control station. A collaborator from ESCOM-IPN developed and trained the computer vision model; we integrated its detection and alerting capabilities into the system.

The prototype was demonstrated through controlled campus flights and an academic evaluation. It was not deployed as an operational wildfire response system.

| Dimension | Outcome |
| --- | --- |
| Physical UAVs tested | 1 |
| Communication links | Independent telemetry and video |
| Core ground platform | Locally hosted application services |
| Validation | Controlled field tests and academic demonstration |
| My role | Systems integration and UAV engineering |

## Project demonstration

[Watch or download the 60-second engineering showcase (MP4)](media/ENG-002-TeleFireGuardIA.mp4)

The demonstration includes assembly, telemetry and FPV hardware, field trials, the ground control station, route comparison, a controlled smoke test and landing. It is a retrospective showcase of an academic prototype, not an operational deployment or a complete validation report.

## Engineering challenge

Natural reserves may lack reliable Internet connectivity. The goal was to integrate a physical aircraft, locally received telemetry and video, stored flight missions, optional route optimization and operator alerts within one ground control experience, under academic time, energy and budget constraints.

The design targeted reduced connectivity dependence. Core operations were local, but authentication, media uploads and online basemaps in the retained source still had external dependencies.

## My contribution

- Researched and selected hardware and communication technologies; the advisor assisted with hardware procurement and Mission Planner guidance.
- Assembled the airframe, integrated electronics, adapted mounting and wiring, and performed iterative calibration.
- Designed and configured the independent telemetry and FPV video links.
- Implemented the ground application, mission management, telemetry processing, database and route-ordering logic.
- Integrated the independent camera service and collaborator-developed vision interface.
- Planned and executed progressive subsystem and integrated field validation.

The computer vision dataset preparation and model training were performed by my ESCOM-IPN collaborator. Detection and alerts were a shared integration responsibility. The project was submitted as an individual thesis due to institutional administrative arrangements.

## System architecture

![Conceptual system architecture](architecture/system-architecture.svg)

The platform combines embedded flight control, two wireless links and modular local ground services. The diagrams describe functional architecture reconstructed from the thesis, project account and retained source snapshots; they are not certified wiring or deployment diagrams.

## Hardware and communication

![Hardware architecture](architecture/hardware-architecture.svg)

| Component | Function |
| --- | --- |
| Holybro X500 V2 | Quadrotor platform |
| Pixhawk 6C Pro / ArduPilot | Flight control and mission execution |
| M8N GPS | Positioning |
| 3DR radios, 915 MHz | Bidirectional MAVLink telemetry and commands |
| FPV, 5.8 GHz | Independent video transmission |
| USB capture / ground receiver | Video reception on the base station |

![Communication architecture](architecture/communication-architecture.svg)

Independent RF links were selected to address different telemetry and video requirements. Range, antenna orientation, channel compatibility, and power consumption informed practical testing. The retained flight backend communicates using pymavlink over a serial link; exact final deployment settings were not independently reproduced.

## Software architecture

![Software architecture](architecture/software-architecture.svg)

| Technology | Purpose |
| --- | --- |
| Python / Django / Django Channels | Mission and device management, REST interfaces, telemetry WebSockets |
| pymavlink | Flight communication |
| Flask / OpenCV | Independent camera acquisition, MJPEG stream and JPEG snapshots |
| React / Vite | Operator interface, mission selection, telemetry, video and alerts |
| PostgreSQL | UAV, route, user and notification persistence |
| YOLOv11 | Collaborator-developed vision model integrated through a separate service |

The reviewed client requests reduced-resolution camera frames for inference and renders returned detection results. The retained application uses external services for authentication, media upload and basemap tiles; fully offline operation of every feature is therefore not established.

### Route optimization

The operator could compare stored waypoint routes before flight. The thesis and UI call the optional optimizer A*, but the retained implementation evaluates permutations of intermediate waypoints using cumulative coordinate distance and fixed endpoints. I describe it here as **exhaustive route ordering**, not conventional heuristic A*. Its factorial scaling makes it unsuitable for large waypoint sets without further redesign.

## Engineering decisions

| Decision | Rationale | Trade-off |
| --- | --- | --- |
| Independent telemetry and video links | Match data and image transmission requirements | Two RF chains to configure and validate |
| Ground-based inference | Reduce airborne processing and energy demand | Dependence on live video reception and ground computing |
| Separate camera and navigation services | Distinct responsibilities and intended fault isolation | More interfaces and service coordination |
| WebSockets for telemetry | Push data to the operator interface | Connection health and reconnection need explicit management |
| Local core services | Reduce dependence on Internet connectivity | External authentication, media and map dependencies remained |

## Validation and results

Progressive tests covered calibration, reference missions in Mission Planner, ground communication checks, independent video and telemetry, integrated flights and controlled smoke detection. The final academic demonstration included aircraft operation and operator visibility of mission information.

| Reported result | Qualification |
| --- | --- |
| Field flight distance up to 300 m at 5 m altitude | Thesis p. 114; not a maximum RF range or proven aircraft–operator separation |
| Telemetry latency under 400 ms | Thesis p. 114; backend-to-frontend, not end-to-end RF latency |
| Original route ~310 m; optimized route ~230 m | Thesis p. 120; estimated distances, approximately 26% difference |
| Reported route duration ~18 min vs. ~13 min | Thesis p. 120; individual calculation/simulation/physical-test provenance unresolved |
| Controlled smoke detection and alerts | Thesis p. 128 and retrospective account; not a wildfire deployment |

The route evaluation combined calculations, simulation and physical tests. These are reported thesis results, not independently audited benchmarks. No quantified battery savings, maximum RF range, operational forest coverage or guaranteed detection rate are claimed.

The showcase illustrates the physical tests and application screens; it does not independently verify all numerical results.

## Challenges and lessons learned

- Electrical interference and calibration required practical iteration; wiring was reorganized and connections secured.
- Antenna alignment and FPV channel compatibility affected link quality.
- Software interfaces and frame dimensions required coordination between navigation, camera and vision services.
- Modularity helped define integration boundaries and troubleshooting responsibilities; formal fault-tolerance testing was not established.

The most valuable lesson was to validate interfaces progressively across physical, communication and application layers before integrated testing.

## Limitations and future evolution

The prototype was not production-ready flight software. Low-battery automatic return-to-launch and full graphical route creation were incomplete. Explicit reconnection behavior, fully offline authentication and evidence persistence, and environmental reliability were not established by the reviewed source.

![Proposed future architecture — not implemented](architecture/future-architecture.svg)

Future work would evaluate onboard processing, local-first storage and maps, structured observability, reproducible container deployment, energy and RF trade-offs, and validated safety recovery under operator supervision.

## Credits and sources

- Eduardo León — systems integration, UAV engineering, ground software and field testing.
- ESCOM-IPN collaborator — computer vision dataset preparation, model development and training; shared detection/alert integration.
- UPIITA-IPN academic advisor — guidance and selected hardware procurement support.
- Primary evidence: 2025 undergraduate thesis, historical code snapshots, retrospective project account and original demonstration media.

This public case study presents historical engineering evidence and retrospective analysis. Source repositories are not included in this case study; their publication requires separate review of credentials, configuration, third-party rights and contribution attribution.
