# TERRAFLOW — Smart Hill Agriculture System (SIH 2025)

**Smart India Hackathon 2025** hardware submission by **Team Agniminds_KH** (Team ID: `77576`) for problem statement **SIH25062**: *"Implementation of Smart Agriculture for Efficient Cultivation in Hilly Regions."*

TERRAFLOW is an **IoT, AI, and solar-powered irrigation system** tailored for the hilly terrain of **Jorethang, South Sikkim**, combining dual-axis solar tracking, elevated erosion-resistant canals, cascade reservoirs, and cloud/mobile decision support to save **30–40% water** while protecting fertile topsoil.

- **Event:** Smart India Hackathon 2025 (Hardware Edition)
- **Problem Statement:** `SIH25062` — Agriculture, Food Tech & Rural Development
- **Team:** `Agniminds_KH` (ID: `77576`)
- **Full Submission Deck:** [TERRAFLOW_SIH2025_Agniminds_KH.pdf](./docs/TERRAFLOW_SIH2025_Agniminds_KH.pdf)

---

## Core Innovations
- **Erosion-Resistant Canal Design:** Water channels constructed 3–4 ft from the terrain edge and elevated **20 cm** to curb runoff and preserve topsoil.
- **Cascade Reservoir Storage:** Multiple small terrace reservoirs backed up by a main storage tank.
- **Dual-LDR Solar Tracking:** Automatically rotates the solar panel toward maximum sunlight to power pumps, valves, and sensors off-grid.
- **AI Irrigation Scheduling:** Uses soil moisture, temperature, humidity, rainfall, and weather signals to recommend crop-specific optimum watering.
- **Farmer Monitoring & Alerts:** **Blynk** mobile/web dashboard + **Emergent AI Dashboard** displaying live telemetry and low-water alerts (< 20%).

## Hardware & Software Stack
- **Hardware:** ESP32, Arduino, Soil Moisture Sensor, DHT11 (Temperature & Humidity), Ultrasonic Water-Level Sensor, Solenoid Valve, Water Pump, OLED Display, RGB Status LED, Rotating Solar Panel, Dual LDR Sensors, Servo Motors.
- **Software:** Blynk App / Web Dashboard · Emergent AI Crop Advisory Dashboard.

---

## Submission Pitch Deck

### Slide 1 — Problem Statement & Team
![SIH 2025 Title Slide](./images/slide_page_1.png)

### Slide 2 — TERRAFLOW Solution Overview
![TERRAFLOW Overview](./images/slide_page_2.png)

### Slide 3 — Technical Approach & Architecture
![Technical Approach](./images/slide_page_3.png)

### Slide 4 — Feasibility, Viability & Risk Mitigation
![Feasibility and Viability](./images/slide_page_4.png)

### Slide 5 — Impact & Benefits
![Impact and Benefits](./images/slide_page_5.png)

### Slide 6 — Research & References
![Research and References](./images/slide_page_6.png)

## Repository Structure
```text
├── docs/
│   └── TERRAFLOW_SIH2025_Agniminds_KH.pdf
├── images/
│   ├── slide_page_1.png
│   ├── slide_page_2.png
│   ├── slide_page_3.png
│   ├── slide_page_4.png
│   ├── slide_page_5.png
│   └── slide_page_6.png
└── README.md
```
