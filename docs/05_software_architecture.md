# Plarail Automation: Software Architecture

With the hardware and layout planned, this document outlines the software stack required to bring the system to life, specifically focusing on how the edge devices (ESP32) communicate with the central dispatcher and the frontend dashboard (which will handle audio playback).

##  System Components

```text
  +--------------------------------+
  |        1. Edge (ESP32)         |
  |  (C++ / IR Sensors / Servos)   |
  +--------------------------------+
                  |
             [MQTT / WiFi]
                  |
                  v
  +--------------------------------+
  | 2. Message Broker (Mosquitto)  |
  +--------------------------------+
                  |
             [MQTT / TCP]
                  |
                  v
  +--------------------------------+
  |  3. Backend Dispatcher Logic   |
  |      (Python / uv / FastAPI)   |
  +--------------------------------+
                  |
         [WebSockets / HTTP]
                  |
                  v
  +--------------------------------+
  |     4. Frontend Dashboard      |
  |    (Vue 3 / TS / Audio API)    |
  +--------------------------------+
```

The software architecture consists of four distinct components:

### 1. The Edge (ESP32 Firmware)
*   **Role:** The "dumb" but fast sensory and motor layer.
*   **Protocol:** MQTT over WiFi.
*   **Responsibilities:**
    *   Continuously monitor the IR sensors.
    *   Publish an MQTT message immediately when a sensor state changes.
    *   Subscribe to command topics and move servos when instructed.
    *   *Rule of thumb:* The ESP32 does not make routing decisions; it only reports what it sees and does what it is told.

### 2. The Message Broker
*   **Role:** The central nervous system for routing messages.
*   **Technology:** Eclipse Mosquitto (a lightweight open-source MQTT broker).
*   **Hosting:** Can be run via Docker on your local laptop, a Raspberry Pi, or a mini PC on the same WiFi network.

### 3. The Backend Dispatcher (Central Logic)
*   **Role:** The "Brain" of the railway.
*   **Technology:** Modern Python (managed via `uv`), utilizing an async framework like FastAPI or Starlette.
*   **Responsibilities:**
    *   Connect to the MQTT broker (using an async client like `aiomqtt`) and listen to edge devices.
    *   Maintain an internal state of the entire track (train locations, switch positions).
    *   Execute the automation logic (e.g., "If Train A is at Sensor 1, ensure Switch 1 is open").
    *   Host a WebSocket server to push real-time updates to the Frontend.
    *   Serve the bundled Frontend application as static files, ensuring a single cohesive deployment.

### 4. The Frontend Dashboard
*   **Role:** The UI and Audio player.
*   **Technology:** Vue 3 + TypeScript.
*   **Deployment Strategy:** Built as a static bundle and served directly by the Python backend. No separate frontend server is required during normal operation.
*   **Responsibilities:**
    *   Connect to the Backend via WebSockets.
    *   Render a digital map of the track, showing real-time train positions and switch states.
    *   Provide manual control buttons (e.g., an "Emergency Stop" button that sends a command to the backend).
    *   **Audio:** Listen for specific WebSocket events (like `{"event": "train_arrived", "station": 1}`) and trigger the HTML5 `<audio>` API to play the appropriate MP3 file.

---

##  The Data Flow Example (Audio Trigger)

Here is exactly how Option A (Frontend Audio) flows through the architecture in real-time:

1. **Physical Event:** A train passes the IR sensor at Station 1.
2. **ESP32 -> Broker:** The ESP32 publishes an MQTT message:
   *   *Topic:* `plarail/station1/sensor`
   *   *Payload:* `{"state": "triggered"}`
3. **Broker -> Backend:** The Mosquitto broker instantly forwards this message to the Backend Dispatcher.
4. **Backend Processing:** 
   *   The Backend logs the event.
   *   The Backend executes its logic: "A train arrived! I need to stop it." It publishes an MQTT message `plarail/station1/stop_servo` -> `{"command": "engage"}`.
   *   The Backend simultaneously emits a WebSocket event to all connected dashboards: `{"type": "audio", "file": "hassha_melody_1.mp3"}`.
5. **Backend -> Frontend:** The web dashboard receives the WebSocket event and instantly plays the audio file through the laptop/iPad speakers.
