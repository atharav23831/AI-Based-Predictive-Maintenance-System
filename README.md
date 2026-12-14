# 🛠️ AI-Based Predictive Maintenance System

**An Industrial IoT platform that watches machines in real time, scores their health, estimates remaining useful life, and alerts operators on the dashboard and on Telegram, before the machine fails.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![scikit-learn](https://img.shields.io/badge/Random%20Forest-F7931E?logo=scikitlearn&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-RTDB-FFCA28?logo=firebase&logoColor=black)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?logo=espressif&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Bot%20Alerts-26A5E4?logo=telegram&logoColor=white)

An ESP32 reads **temperature, vibration and current** from a machine and streams the data to a Flask backend. The backend combines a **Random Forest model**, **weighted sensor fusion** and **hard sensor limits** into one hybrid decision, then publishes a health score, failure risk, remaining useful life and alert severity to a live dashboard backed by Firebase.

<p align="center">
  <img src="docs/screenshots/05-warning-motor.jpg" alt="Dashboard showing a warning: 80.2% health, 3 months remaining useful life, adjustable fusion weights" width="900"/>
</p>

---

## Highlights

| | |
|---|---|
| 🔌 **Real hardware, end to end** | ESP32 + DS18B20 (temperature), SW420 (vibration) and ACS712 (current), sending JSON to the backend over Wi-Fi. |
| 🧠 **Hybrid anomaly engine** | An alert fires if the **Random Forest** predicts a fault, **or** the fused health score drops too low, **or** a sensor crosses its hard limit. Three independent safety nets. |
| ⚖️ **Weighted sensor fusion** | Each sensor is normalised against its machine-specific threshold, weighted per machine profile, and combined into a 0–100% health score. Weights are adjustable live from the dashboard. |
| ⏳ **Remaining Useful Life** | The health score maps to an RUL estimate (months, weeks or days) so maintenance can be planned instead of reactive. |
| 🏭 **Machine profiles** | Motor, Refrigerator, Conveyor, Washing Machine, AC and more, each with its own thresholds and sensor weights. One system, many machines. |
| 🚨 **Smart alerting** | Four severity levels and a 60-second cooldown per machine, so the database and Telegram don't get spammed unless the situation **worsens**. |
| 📊 **Live dashboard** | Real-time telemetry charts, health, failure risk and RUL via Firebase Realtime Database, behind admin authentication. |

## Screenshots

| Normal operation | Warning on an AC profile |
|:---:|:---:|
| <img src="docs/screenshots/04-normal-operation.jpg" alt="Normal operation" width="440"/> | <img src="docs/screenshots/06-warning-ac-profile.jpg" alt="Warning detected for AC profile with 58.5% health" width="440"/> |

| Live telemetry (last 30 readings) | Admin sign-in |
|:---:|:---:|
| <img src="docs/screenshots/01-live-telemetry.jpg" alt="Live telemetry charts with fault detected" width="440"/> | <img src="docs/screenshots/02-admin-login.jpg" alt="Admin authentication" width="440"/> |

<!--
OPTIONAL BUT STRONG: add a photo of the hardware setup and a Telegram alert screenshot, e.g.
| Hardware setup | Telegram alert |
|:---:|:---:|
| <img src="docs/screenshots/hardware.jpg" width="440"/> | <img src="docs/screenshots/telegram-alert.jpg" width="440"/> |
-->

## Architecture

```mermaid
flowchart LR
    subgraph Edge["IoT edge"]
        T[DS18B20<br/>Temperature] --> E
        V[SW420<br/>Vibration] --> E
        A[ACS712<br/>Current] --> E
        E[ESP32]
    end

    E -->|JSON over HTTP POST| F

    subgraph Backend["Flask backend (app.py)"]
        F[Machine profile<br/>thresholds + weights] --> RF[Random Forest<br/>model.pkl]
        F --> SF[Weighted sensor fusion<br/>health score]
        SF --> RUL[Remaining Useful Life]
        RF --> H{Hybrid<br/>anomaly engine}
        SF --> H
        F -->|hard limits| H
        H --> SEV[Severity +<br/>60 s cooldown]
    end

    SEV -->|readings + alerts| FB[(Firebase<br/>Realtime Database)]
    SEV -->|alert message| TG[Telegram Bot API]
    FB --> D[Live dashboard]
```

## How the intelligence works

### 1. Machine profiles
A motor can run at 75 °C, but a refrigerator should alarm at 15 °C. Each profile defines its own **thresholds** and **sensor weights**, so the same pipeline judges every machine by its own standards.

### 2. Random Forest model
A pre-trained Random Forest (`model.pkl`) takes `[temperature, vibration, current]` and flags combinations that look abnormal, including patterns that simple per-sensor limits would miss.

### 3. Weighted sensor fusion → health score
1. **Normalise:** how close is each reading to its maximum threshold?
2. **Weight:** multiply by the profile's sensor weight (weights must sum to 1, and the dashboard shows when they are balanced).
3. **Invert:** subtract the combined anomaly score from 100 to get **Health %**.

| Health | State |
|---|---|
| 100% | Perfect health |
| below 50% | Warning |
| below 30% | Critical |

### 4. Remaining Useful Life

| Health score | Estimated RUL |
|---|---|
| 90 – 100% | 6 months |
| 70 – 89% | 3 months |
| 50 – 69% | 1 month |
| 30 – 49% | 10 days |
| below 30% | Critical condition |

### 5. Hybrid decision and severity
An alert is raised when **any** of these is true: the ML model predicts a fault, the health score is too low, or a sensor exceeds its hard limit. The result is graded **Low (normal) → Medium (warning) → High (severe violation) → Critical (extreme)**.

### 6. Alert cooldown and Telegram
The server remembers the last alert per machine and enforces a **60-second cooldown**, unless the severity gets worse. Valid alerts are sent to a **Telegram bot** through the Bot API, so operators are notified even when they are away from the dashboard.

## Hardware

| Component | Role |
|---|---|
| **ESP32** | Edge microcontroller: reads sensors, connects to Wi-Fi, POSTs JSON to the backend |
| **DS18B20** | Temperature. Overheating signals friction or electrical overload |
| **SW420** | Vibration. Excess vibration signals loose bearings, misalignment or wear |
| **ACS712** | Current. Spikes signal mechanical strain or electrical faults |


## Tech stack

| Layer | Technologies |
|---|---|
| Edge | ESP32, DS18B20, SW420, ACS712 |
| Backend | Python, Flask |
| Machine learning | Random Forest (scikit-learn), weighted sensor fusion |
| Database and realtime | Firebase Realtime Database |
| Alerts | Telegram Bot API (`requests`) |
| Frontend | HTML, CSS, JavaScript dashboard with live charts, admin authentication |

## Getting started

### Prerequisites
- Python 3.10+
- A Firebase project with Realtime Database enabled
- A Telegram bot token and chat ID (create a bot with [@BotFather](https://t.me/BotFather))
- ESP32 board with the three sensors (or a data simulator)

### 1. Clone and install

```bash
git clone https://github.com/atharav23831/AI-Based-Predictive-Maintenance-System.git
cd AI-Based-Predictive-Maintenance-System
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Configure

Set your Firebase database URL and credentials, and your Telegram bot token and chat ID (as environment variables or in a config file that is **not** committed to Git).

### 3. Run the backend

```bash
python app.py
```

### 4. Flash the ESP32
Upload the firmware, set your Wi-Fi credentials and the backend URL, then power the board. Readings appear on the dashboard within seconds.

### 5. Open the dashboard
Sign in with your admin account, pick a **machine profile**, and watch health, RUL and alerts update live.

## Honest limitations

- This is a **prototype** validated on small-scale hardware, not a certified industrial system.
- RUL is a **rule-based estimate derived from the health score**, not a separately trained prognostics model.
- The Random Forest's quality depends on its training data, so it should be retrained and validated on real failure data from the target machines before production use.

## Roadmap

- [ ] Train a dedicated RUL model on run-to-failure data
- [ ] Per-machine learned baselines instead of fixed thresholds
- [ ] Historical analytics and alert history view
- [ ] Docker setup and automated tests with GitHub Actions
- [ ] MQTT support for large sensor fleets

## Author

**Atharav Date** · [GitHub](https://github.com/atharav23831) · [LinkedIn](https://linkedin.com/in/atharav-date)

Developed as an industry project with MakeTechBerry LLP (Feb 2026 – May 2026).
