# Plarail Automation: Wiring & Electronics Guide

This guide explains how to connect the ESP32, the SG90 servos, and the IR sensors together. 

** CRITICAL WARNING: Power Management**
The most common mistake when working with servos and microcontrollers is trying to power the servos directly from the ESP32's `5V` (or `VIN`) pin. While one small servo *might* work, three servos will draw too much current (Amps). This will cause a voltage drop, forcing the ESP32 to constantly reboot (brownout), or worse, it will permanently burn out the ESP32's voltage regulator.

**The Golden Rule:** The servos must get their 5V power directly from the external power supply, NOT through the ESP32. However, **all devices must share a common Ground (GND).**

---

##  The Wiring Setup

### Power Distribution Diagram
```text
                     [ 5V Power Supply ]
                       (+)         (-)
                        |           |
 +----------------------|-----------|----------------------+
 | Breadboard (+) Rail  |           |                      |
 +----------------------|-----------|----------------------+
           |            |           |           |
         [VIN]        [5V]        [5V]        [VCC]
        (ESP32)     (Servo 1)   (Servo 2)  (IR Sensor 1)
         [GND]        [GND]       [GND]       [GND]
           |            |           |           |
 +----------------------|-----------|----------------------+
 | Breadboard (-) Rail  |           |                      |
 +----------------------|-----------|----------------------+
```

### 1. Power Distribution (The Breadboard Rails)
Your breadboard has two long power rails running down the sides (usually marked with a red line `+` and a blue/black line `-`).
1. Connect the `Positive (+)` wire from your 5V Power Supply to the red `+` rail on the breadboard.
2. Connect the `Negative (-)` or `Ground` wire from your 5V Power Supply to the blue/black `-` rail on the breadboard.
3. Connect a jumper wire from the breadboard's blue/black `-` rail to **any `GND` pin** on the ESP32. *(This establishes the critical common ground).*
4. Connect a jumper wire from the breadboard's red `+` rail to the **`VIN` or `5V` pin** on the ESP32. *(This powers the ESP32 from the external supply. You don't need to plug it into USB unless you are uploading code).*

### 2. Wiring the SG90 Servos (x3)
Each SG90 servo has a 3-wire cable:
*   **Brown / Black:** Ground (GND) -> Connect to the breadboard's `-` rail.
*   **Red:** Power (5V) -> Connect to the breadboard's `+` rail.
*   **Orange / Yellow:** Signal (PWM) -> Connect to specific GPIO pins on the ESP32.
    *   Servo 1 (Turnout): Connect to ESP32 Pin `GPIO 13`
    *   Servo 2 (Station Track 1): Connect to ESP32 Pin `GPIO 12`
    *   Servo 3 (Station Track 2): Connect to ESP32 Pin `GPIO 14`

### 3. Wiring the IR Sensors (x2)
Each IR sensor module usually has 3 (sometimes 4) pins:
*   **GND:** Ground -> Connect to the breadboard's `-` rail.
*   **VCC:** Power (3.3V or 5V) -> Connect to the breadboard's `+` rail (or the ESP32's `3V3` pin). Most of these sensors work fine on 5V.
*   **OUT / DO:** Digital Output Signal -> Connect to specific GPIO pins on the ESP32.
    *   Sensor 1 (Station Entry): Connect to ESP32 Pin `GPIO 27`
    *   Sensor 2 (Station Exit/Clear - optional, but good for Phase 2): Connect to ESP32 Pin `GPIO 26`

---

##  Summary Pinout Table

| Component | Pin Name | ESP32 Connection | Notes |
| :--- | :--- | :--- | :--- |
| **Power Supply** | 5V (+) | Breadboard `+` Rail | Also connected to ESP32 `VIN` |
| **Power Supply** | GND (-) | Breadboard `-` Rail | Also connected to ESP32 `GND` |
| **Servo 1** (Turnout) | Signal (Orange) | `GPIO 13` | |
| **Servo 2** (Stop 1) | Signal (Orange) | `GPIO 12` | |
| **Servo 3** (Stop 2) | Signal (Orange) | `GPIO 14` | |
| **IR Sensor 1** | OUT / DO | `GPIO 27` | |
| **IR Sensor 2** | OUT / DO | `GPIO 26` | |
