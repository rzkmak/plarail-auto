# Plarail Automation: Hardware & Layout Plan

The initial focus for automation is the **"Passing Loop"**. This allows two trains to run on a single main track without crashing by taking turns at a two-track station.

##  The Physical Layout: The Passing Loop

Imagine a standard oval track. On one side of the oval, the track splits into two parallel tracks (a station) and then merges back together.

```text
                 (Main Loop Curve)
               /-------------------\
              /                     \
             /                       \
   [Turnout]<---[ IR Sensor ]         >[Merge]
     |       \                       /
   Servo 1    \---[Stop 1]----------/  (Station Track 1)
               \   |               /
                \-[Stop 2]--------/    (Station Track 2)
                   |
                Servos 2 & 3
```

**How it works physically:**
1. Train A is stopped at Station Track 1.
2. Train B approaches the station from the main loop.
3. A sensor detects Train B approaching.
4. A motor flips the track switch to route Train B into Station Track 2.
5. Train B enters Station Track 2 and hits a mechanical stop, pausing.
6. A motor flips the stop on Station Track 1, allowing Train A to depart.

---

##  Bill of Materials (BOM)

For auditing and history tracking purposes, this BOM assumes no prior hardware ownership and includes both the Tomica Plarail plastic components and the necessary electronics.

### Part A: Tomica Plarail Track Components
To build the "Passing Loop" layout, you need the following standard Plarail pieces:

*   **Standard Straight Tracks (R-01)** (Need ~6 tracks). *Estimated Cost:* **~600 JPY** (Usually sold in packs of 4 for ~300 JPY)
*   **Standard Curved Tracks (R-03)** (Need 8 tracks to make the loop turns). *Estimated Cost:* **~600 JPY** (Usually sold in packs of 4 for ~300 JPY)
*   **Turnout Tracks L/R (R-11)** (Need 1 pair). *Estimated Cost:* **~400 JPY**
*   **Stop Tracks (R-08)** (Need 2 tracks for the station). *Estimated Cost:* **~400 JPY** (Sold in packs of 2)
*   **Motorized Trains** (Need 2 distinct trains). *Estimated Cost:* **~4,000 JPY** (~2,000 JPY per train)

*Subtotal Plarail Cost:* **~6,000 JPY**

---

### Part B: Electronic Automation Hardware
To automate the layout above, you need the following electronics:

### 1. The Brain
*   **1x ESP32 Development Board** 
    *   *Clarification:* Boards marketed as "NodeMCU-32S" or "ESP32 DevKit V1" are functionally identical from a software perspective as they share the same core ESP32-WROOM chip. Any highly-rated standard ESP32 board works perfectly.
    *   *Language Compatibility:* The ESP32 firmware will be written in **C++ (PlatformIO)**. Even though the backend is Python, C++ is strongly recommended for the ESP32 because the libraries for controlling precise servo timing and managing MQTT over WiFi are bulletproof and "just work".
    *   *Estimated Cost:* **~1,000 JPY**

### 2. The Muscles (Actuators)
*   **3x SG90 Micro Servos** 
    *   *Why?* Mechanically links to the manual levers on the Plarail tracks to control routing and stop/go stations.
    *   *Estimated Cost:* **~1,200 JPY** (Usually sold in packs of 3 to 5)

### 3. The Eyes (Sensors)
*   **2x IR (Infrared) Obstacle Avoidance Sensors**
    *   *Why?* Detects when a train passes by reflecting an invisible light beam.
    *   *Estimated Cost:* **~500 JPY** (Often sold in pairs or packs of 5)

### 4. Supporting Electronics
*   **1x Solderless Breadboard & Jumper Wires** (Male-to-Male and Male-to-Female).
    *   *Why?* For plugging everything together without soldering.
    *   *Estimated Cost:* **~800 JPY**
*   **1x 5V Power Supply** (e.g., a 5V/2A AC adapter with a barrel jack to breadboard adapter).
    *   *Why?* Servos draw high current. You cannot power 3 servos directly from the ESP32's tiny regulator without burning it out. You need a dedicated power source.
    *   *Estimated Cost:* **~1,000 JPY**

*Subtotal Electronic Cost:* **~4,500 JPY**

---

**Estimated Total Project Cost:** **~10,500 JPY**
