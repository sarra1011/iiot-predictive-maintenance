# Industrial IoT Predictive Maintenance with Node-RED

A simulated Industrial IoT system that monitors three motors, detects and diagnoses faults in real time, sends email alerts and stops a machine before it fails.

## Demo

Bearing wear is injected on M1 and a cooling failure on M2. The health score drops, the fault is diagnosed and the machine is stopped once critical.

![Demo](docs/demo.gif)

## Features

- Temperature, humidity, vibration and current sensors, simulated for three motors
- MQTT transport with an embedded broker, no external install
- Statistical anomaly detection against a learned baseline, with rule-based diagnosis
- Threshold alarms shown on the dashboard and sent by email
- Remaining useful life estimate
- Automatic stop of a critical machine
- Real-time dashboard with fault injection buttons

## Architecture

```mermaid
flowchart LR
    S[Motor simulator] -->|factory/+/telemetry| B[(MQTT broker)]
    B --> D[Anomaly detection and diagnosis]
    B -.-> S
    D --> R[Threshold rules]
    D --> A[Safety: auto-stop]
    D --> UI[Dashboard]
    R --> UI
    R --> M[Email alert]
    A -->|factory/+/cmd stop| B
    UI -->|fault or repair command| B
```

## Screenshots

### Machine state and fault injection
![Dashboard](docs/dashboard.png)

### Real-time charts
![Charts](docs/charts.png)

### Alerts
![Alerts](docs/alerts.png)

### Node-RED flow
![Flow](docs/flow.png)

## Sensors

| Sensor | Normal range (simulated) | Alarm threshold |
|---|---|---|
| Temperature | 50 to 58 °C | > 60 °C |
| Humidity | 40 to 55 % | > 70 % |
| Vibration | 1.5 to 2.5 mm/s | > 4.5 mm/s |
| Current | 9 to 11 A | statistical detection only |

## How detection works

1. **Baseline:** the first 30 samples of each motor give the mean and standard deviation of temperature, vibration and current.
2. **Anomaly score:** the largest absolute smoothed z-score of those three signals.
3. **Health:** 100 minus 3 points per unit of score above 2.
4. **Diagnosis** (score above 4): high current means overload, otherwise high vibration means bearing wear, otherwise high temperature means cooling failure.
5. **Safety:** health below 30 % is critical and publishes a `stop` command.
6. **Remaining useful life:** linear extrapolation of the recent health trend.

Humidity is monitored by the threshold rule only.

## Getting started

Requires [Node.js](https://nodejs.org) 18 or later.

```bash
npm install
npm start
```

- Dashboard: http://localhost:1880/dashboard/factory
- Flow editor: http://localhost:1880

Wait about 30 seconds for the baseline, then click a fault button. **Repair** restarts a machine.

## Email alerts

1. Create a [Gmail app password](https://myaccount.google.com/apppasswords).
2. In the flow editor, open the email node and set **To**, **Userid** and **Password**.
3. Click **Done**, then **Deploy**.

Alerts are limited to one email per machine and sensor every 5 minutes. Example subject: `[ALERTE IIoT] M2 : Température`.

Credentials are stored locally and are excluded from this repository. The dashboard labels are in French.

## Limitations and next steps

- Sensor data is simulated: connect real sensors through an ESP32.
- No machine learning model is trained: compare with an Isolation Forest.
- MQTT and the editor have no authentication or TLS: secure them before any real deployment.
