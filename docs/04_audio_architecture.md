# Plarail Automation: Audio System Architecture

Adding station melodies (like the famous Japanese *Hassha Melody*) or announcements when a train arrives drastically improves the "Smart Railway" experience. 

Architecturally, there are three main ways to make this happen, ranging from zero extra hardware to dedicated edge audio modules.

---

##  Option A: The "Frontend" Approach (Zero Extra Hardware)

This is the easiest approach if you plan to have a laptop, tablet, or phone nearby displaying the web dashboard.

```text
[IR Sensor] --> [ESP32] --(MQTT)--> [Broker] --(MQTT)--> [Python Backend] 
                                                               |
                                                           (WebSocket)
                                                               |
                                                               v
                                                       [Vue Dashboard]
                                                               |
                                                         (Plays Audio)
```

**How it works:**
1. **Trigger:** The IR sensor detects the train and the ESP32 publishes an MQTT message (`station1/arrival`).
2. **Backend:** The central dispatcher (backend) receives the MQTT message and broadcasts a "play_audio" WebSocket event to all connected web clients.
3. **Playback:** Your web dashboard (running in a browser on your laptop/iPad next to the track) receives the WebSocket event and uses the HTML5 `<audio>` API to play an MP3 file out of the device's high-quality speakers.

**Pros:** No extra hardware cost, zero wiring, high-quality audio, easy to change MP3 files via the web app.
**Cons:** Requires a device running the dashboard to be physically near the track to hear the sound.

---

##  Option B: The "Dedicated Hardware" Approach (DFPlayer Mini)

If you want the track itself to make the sound completely independently of any laptops or iPads, you can add an MP3 module to the ESP32. The industry standard for this is the **DFPlayer Mini**.

```text
[IR Sensor] --> [ESP32] --(Serial TX/RX)--> [DFPlayer Mini]
                   |                              |
                (MQTT)                      (Plays Audio)
                   |                              |
                   v                              v
                [Broker]                      [Speaker]
```

**How it works:**
1. **Hardware:** You wire a DFPlayer Mini module and a small 3W speaker to the ESP32. The MP3 files (station jingles) are loaded onto a MicroSD card inserted into the DFPlayer.
2. **Trigger:** The IR sensor detects the train.
3. **Playback:** The ESP32 sends a Serial command (via a TX/RX pin) directly to the DFPlayer Mini saying "Play track #1". The DFPlayer drives the speaker. 
4. **Broadcast:** The ESP32 simultaneously sends the MQTT message to the backend for logging.

**Extra Hardware Required:**
*   1x DFPlayer Mini Module (~300 JPY)
*   1x MicroSD Card (Any size, ~500 JPY)
*   1x Small 8-ohm 3W Speaker (~300 JPY)

**Pros:** Completely autonomous. The station itself makes the sound.
**Cons:** Requires an SD card, a bit more wiring, and the audio quality depends on the small speaker you buy.

---

##  Option C: The "Retro" Approach (Piezo Buzzer)

If you don't need real MP3 files and just want an 8-bit, retro-style chime or alarm.

**How it works:**
1. **Hardware:** A simple 5V active or passive Piezo Buzzer is wired directly to a single GPIO pin on the ESP32.
2. **Playback:** When the train arrives, the ESP32 generates a PWM signal (a square wave) at specific frequencies to play simple notes (like a digital watch alarm or a retro game chime).

**Extra Hardware Required:**
*   1x Piezo Buzzer (~100 JPY)

**Pros:** Extremely cheap, very easy to wire (2 wires).
**Cons:** Sounds like an old microwave or greeting card. Cannot play voices or real music.

---

##  Recommended Architecture

**Option A (Frontend)** is highly recommended for the initial architecture phase. It requires zero hardware changes to our current plan, allows for unlimited, high-quality audio files, and perfectly leverages the Backend/Frontend architecture we are already designing. 

If you decide later that the track *must* be self-contained, **Option B (DFPlayer)** can be easily patched into the ESP32 as a "Phase 2" hardware upgrade.
