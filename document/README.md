# Table of Contents

## 1. Introduction

- 1.1 [About](1-Introduction/01-About.md)
- 1.2 Objectives and Target Audience
- 1.3 Scope and Non-Goals
- 1.4 Relationship to Other Standards
- 1.5 How to Use This Guide

## 2. Methodology and Framework

### 2.1 Cyber-Physical and Physical AI Device Model

### 2.2 Threat Modeling for Robotic and Embodied Systems

- 2.2.1 Attacker Model and Trust Boundaries
- 2.2.2 Mapping to ATT&CK for ICS and OWASP Robotics Top 10

### 2.3 Rules of Engagement and Kinetic Containment

### 2.4 Testing Methodology and Dual-Scoring

### 2.5 Reproducible Flaw Packaging and Containerized Testbeds

## 3. Robotics Security Testing

### 3.1 Information Gathering (`RSTG-INFO`)

- 3.1.0 Overview
- 3.1.1 OSINT, Vendor Documentation, and Supply Chain
- 3.1.2 Physical Port, Debug Interface, and Sensor Suite Enumeration
- 3.1.3 Network Service and API Footprinting
- 3.1.4 Middleware Computational Graph Introspection
- 3.1.5 Firmware, Container, and AI Model Artifact Fingerprinting

### 3.2 Configuration and Deployment (`RSTG-CONF`)

- 3.2.0 Overview
- 3.2.1 Host OS, Real-Time Kernel, and Accelerator Isolation
- 3.2.2 SROS2 and Zenoh Security Policy Auditing
- 3.2.3 Certificate Authority Chain-of-Trust Validation
- 3.2.4 Network Segmentation and Safety Conduit Isolation
- 3.2.5 Tamper Logging and Component Integrity Verification

### 3.3 Robotics Middleware and IPC (`RSTG-MIDW`)

- 3.3.0 Overview
- 3.3.1 Node Discovery, Graph Hijacking, and Topic/Service Spoofing
- 3.3.2 DDS Security Plugin, Transport Encryption, and Access Control Bypass
- 3.3.3 Parameter Server, Action Server, and Node Lifecycle Manipulation
- 3.3.4 Lightweight and Embedded IPC Security (Zenoh and Micro-ROS)

### 3.4 Application and User Interfaces (`RSTG-APPL`)

- 3.4.0 Overview
- 3.4.1 Web Dashboards, Fleet APIs, and Companion Apps
- 3.4.2 Rosbridge and WebSocket Gateways
- 3.4.3 Telemetry, Sensor Streams, and SLAM Map Exposure
- 3.4.4 Industrial Teach Pendants and Control Boxes

### 3.5 Perception and Sensor Security (`RSTG-SENS`)

- 3.5.0 Overview
- 3.5.1 Inertial and Proprioceptive Sensor Manipulation (IMU, Encoders, Force-Torque)
- 3.5.2 LiDAR and Range-Sensor Spoofing, Replay, and Saturation
- 3.5.3 Vision Sensor Fault Injection and Adversarial Perception
- 3.5.4 GNSS, Localization, and Odometry Spoofing
- 3.5.5 Multi-Sensor Fusion and State Estimation Integrity

### 3.6 Embodied AI and Autonomous Planning (`RSTG-EMAI`)

- 3.6.0 Overview
- 3.6.1 Physical Indirect Prompt Injection
- 3.6.2 Multimodal Jailbreaking and Cross-Modal Adversarial Inputs
- 3.6.3 VLA Backdoors and Physical Environment Triggers
- 3.6.4 World Model, Spatial Memory, and Agentic Task-Planner Manipulation
- 3.6.5 [Unvalidated Model-to-Action Output](3-Robotics_Security_Testing/06-Embodied_AI_and_Autonomous_Planning/05-Unvalidated_Model_to_Action_Output.md)

### 3.7 Functional Safety and Actuation (`RSTG-SAFE`)

- 3.7.0 Overview
- 3.7.1 Safety Controllers and Safety PLCs
- 3.7.2 Emergency Stop (E-Stop) and Hardware Watchdog Bypass
- 3.7.3 Actuator and Cobot Kinematic Envelope Limits
- 3.7.4 Runtime Invariants and Safety-Security Conflicts

### 3.8 Command Authority and Arbitration (`RSTG-CMDA`)

- 3.8.0 [Overview](3-Robotics_Security_Testing/08-Command_Authority_and_Arbitration/00-Overview.md)
- 3.8.1 Command Source Inventory and Trust Tiers
- 3.8.2 Teleoperation Channel Security
- 3.8.3 [Priority Arbitration and Conflicting Command Resolution](3-Robotics_Security_Testing/08-Command_Authority_and_Arbitration/03-Priority_Arbitration_and_Conflicting_Command_Resolution.md)
- 3.8.4 [Authority Handover and Link-Loss Fail-Safe Behavior](3-Robotics_Security_Testing/08-Command_Authority_and_Arbitration/04-Authority_Handover_and_Link-Loss_Fail-Safe_Behavior.md)
- 3.8.5 [Authority Escalation Across Control Sources](3-Robotics_Security_Testing/08-Command_Authority_and_Arbitration/05-Authority_Escalation_Across_Control_Sources.md)

## 4. Planned for v1.1 and Later

- 4.1 Hardware and Firmware Security
- 4.2 Industrial Networks and Fieldbus Protocols
- 4.3 Cloud Telemetry and Digital Twins
- 4.4 Robot Wireless Provisioning and Onboarding
