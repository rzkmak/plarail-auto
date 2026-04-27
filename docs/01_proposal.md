# Tomica Plarail Automation: Project Proposal

This document outlines a high-level draft and proposal for automating a Tomica Plarail train system. This project bridges the gap between software engineering and the physical world, offering a mix of microcontrollers, IoT communication, backend logic, and frontend visualization.

##  Project Vision
Transform a standard, mechanical Tomica Plarail layout into a "Smart Railway" system. The goal is to build a centralized dispatch system that can track trains, control their routes, prevent collisions, and allow for web-based manual overrides.

##  System Architecture Overview

The project can be divided into three main tiers:

### 1. Hardware & Physical Layer (The "Edge")
This layer interacts directly with the physical Plarail components.

*   **Sensors (Inputs):** Infrared (IR) Break-Beam Sensors placed across the track to detect a train passing.
*   **Actuators (Outputs):** Micro-servo motors (e.g., SG90) attached to the manual levers of Plarail switch tracks to change routes and stop/go stations.
*   **Microcontrollers:** ESP32 or ESP8266 to read the sensors and drive the servos.

### 2. Communication Layer
How the hardware talks to the software.
*   **Protocol:** MQTT (Message Queuing Telemetry Transport).
*   **Broker:** A Mosquitto MQTT Broker running on a Raspberry Pi (or a local machine). 
    *   *Example Topic:* `plarail/station1/sensor` -> Payload: `TRIGGERED`
    *   *Example Topic:* `plarail/switchA/command` -> Payload: `TURN_LEFT`

### 3. Software Layer (Backend & Frontend)
*   **Backend Controller (The "Dispatcher"):**
    *   A central service written in Go, Python, or Node.js.
    *   Maintains the state of the system and executes automation logic (e.g., "If train arrives at Station A, wait 5 seconds, switch Point B to the main line, and flip Station A to GO").
*   **Frontend Dashboard:**
    *   A web application connected via WebSockets to the backend.
    *   Displays a real-time digital twin (map) of the track layout and provides manual controls.

---

##  Phased Implementation Plan

1. **Phase 1: Hello World** Control a single Stop/Go track from a computer.
2. **Phase 2: Visibility** Detect a train passing a specific point using sensors.
3. **Phase 3: Basic Automation** Write backend logic to automatically flip a Stop/Go station when a sensor is triggered.
4. **Phase 4: Route Control** Attach servos to turnout tracks and expand backend logic for branching paths.
5. **Phase 5: Digital Twin** Build the web UI dashboard.
