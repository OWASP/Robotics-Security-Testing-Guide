# OWASP Robotics Security Testing Guide (RSTG)

[![OWASP Incubator](https://img.shields.io/badge/OWASP-Incubator%20Project-blue)](https://owasp.org/www-project-robotics-security-testing-guide/)
[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)

The **OWASP Robotics Security Testing Guide (RSTG)** is an open-source effort to build a standardized, hands-on penetration testing methodology for humanoid, industrial, autonomous, and **Physical AI** robotic systems.

Most existing security guides treat software, APIs, and AI models in digital isolation. In robotics and embodied systems, however, digital flaws directly translate into physical actions and safety hazards. The goal of the RSTG is to define practical ways to test this cyber-physical intersection—where compromised code, middleware, sensors, or AI models can manipulate physical movement, expose spatial and camera data, or bypass hardware safety limits.

## Scope & Focus Areas

- **Platform Hardening & Fleet Interfaces:** Auditing host OS/real-time kernel isolation, AI accelerator boundaries, web dashboards, fleet APIs, Rosbridge gateways, and industrial teach pendants.
- **Robotic Middleware & IPC:** Testing methodologies for ROS/ROS 2 computational graphs, DDS security plugins, Zenoh, Micro-ROS, and intra-robot communications.
- **Perception & Sensor Integrity:** Evaluating resilience against spoofing, replay, fault injection, and blinding attacks across LiDAR, IMUs, GNSS, vision sensors, and multi-sensor fusion pipelines.
- **Physical AI & Autonomous Planning:** Testing Vision-Language-Action (VLA) models, world models, spatial memory, and agentic planners against physical prompt injection, cross-modal jailbreaks, backdoors, and unvalidated model-to-action outputs.
- **Functional Safety & Actuation:** Verifying boundaries between software commands, kinematic/torque limits, E-Stop/hardware watchdogs, and safety PLCs.
- **Command Authority & Arbitration:** Evaluating multi-source command priority, teleoperation link-loss fail-safes, and privilege escalation across control channels.

## Getting Involved

We are actively looking for robotics engineers, hardware hackers, Physical AI researchers, and pentesters to help author and peer-review test cases.

- **Project Leader:** [Meysam Bal-afkan](https://github.com/Galaxy-sc)
- **Infrastructure Team:** [Savio D'souza](https://github.com/S3DFX-CYBER)
- **Contributor Recognition:** All contributors to this project are officially recognized and rewarded through the [OWASP Community Recognition Tool (OWASP-CRT)](https://crt.owasp.org).

Check the Table of Contents and open Issues to pick a test case, or open a new Issue if you want to propose an addition or improvement.

## License

This project is licensed under the [Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0)](LICENSE.md).
