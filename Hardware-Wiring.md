# Hardware & Wiring

## 🔌 Components
* **Microcontroller:** Arduino Board.
* **Sensors:** Photoresistance (Light sensor).
* **Actuators:** LEDs, Buzzer.
* **Connectivity:** MQTT Protocol.

## ⚙️ Arduino Logic & State Table

The Arduino sensor connects to ThingsBoard via MQTT. It continuously reads light values and manages the environment based on button states.

### Pinout Configuration
* **A3:** Photoresistance (Light Input)
* **Pin 0:** Status LED
* **Pin 1:** LED Control Button
* **Pin 2:** AUTO Mode Button
* **Pin 5:** Main LEDs (Actuator)
* **Pin 8:** Buzzer

### Operational Logic
The system reacts to inputs as described below:

| Input / Condition | State | Action Triggered |
| :--- | :--- | :--- |
| **Button "AUTO" (Pin 2)** | Pressed | Toggles **Auto Mode** ON/OFF. <br> Turns on Pin 0 LED. <br> Activates Buzzer. |
| **Button "LED" (Pin 1)** | Pressed | Manually Toggles Main LEDs (Pin 5). |
| **Light Sensor (A3)** | `Value > 450` **AND** `Auto Mode == ON` | **Auto-Shutdown:** Turns OFF Main LEDs to save energy. |

## 📐 Circuit Diagram

![circuit](https://github.com/user-attachments/assets/bca92431-5202-4c54-b24f-d2595b3f0679)