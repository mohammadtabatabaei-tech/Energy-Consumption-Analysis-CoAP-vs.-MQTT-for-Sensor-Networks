# Energy Consumption Analysis: CoAP vs. MQTT for Sensor Networks

This repository contains a theoretical energy consumption analysis comparing **CoAP** (Constrained Application Protocol) and **MQTT** (Message Queuing Telemetry Transport) protocols within an Internet of Things (IoT) sensor network.

The project evaluates a **24-hour operational scenario** to determine the most energy-efficient communication strategy for battery-constrained devices.

---

## 📋 Project Overview

The system models a network consisting of:

- **Sensor Node**: Measures temperature data and transmits it. Starts in a powered-off state.
- **Value Node**: Receives data and computes a 30-minute average. Starts in a powered-off state.
- **Raspberry Pi (Broker)**: Acts as the MQTT broker and has no power constraints.

### Objective

Calculate and compare the total energy consumption of the Sensor and Value nodes over a 24-hour period using both CoAP and MQTT protocols under ideal Wi-Fi conditions.

---

## ⚙️ Assumptions & Energy Parameters

| Parameter | Value |
|---|---:|
| Transmission Energy \(E_{Tx}\) | 50 nJ/bit |
| Reception Energy \(E_{Rx}\) | 58 nJ/bit |
| Processing Energy \(E_c\) | 2.4 mJ per computation |
| Computation Frequency | Every 30 minutes |
| Network Conditions | Ideal Wi-Fi |

Because the network conditions are assumed to be ideal, the analysis uses:

- Non-confirmable CoAP messages
- MQTT QoS 0 messages
- No packet loss
- Unlimited bandwidth

---

## 📊 Results Summary

The analysis calculates energy consumption based on specific protocol message sizes, measured in bytes, for operations such as:

- Connect
- Subscribe
- Publish
- GET
- PUT

---

## 1. CoAP: Most Efficient Configuration

### Strategy

The CoAP configuration uses **Non-confirmable messages** and avoids Discovery overhead. The Value node sends a **GET Request every 30 minutes**.

To optimize header overhead, the Sensor node batches **6 temperature readings per GET Response**.

### Energy Consumption Over 24 Hours

| Component | Energy Consumption |
|---|---:|
| Sensor Node | 2.392 mJ |
| Value Node | 117.577 mJ |
| **Total** | **119.969 mJ** |

---

## 2. MQTT: QoS 0 Configuration

### Strategy

The MQTT configuration uses **QoS 0**, meaning no acknowledgments are required for Publisher-to-Broker or Broker-to-Client communication.

Data is published every 30 minutes.

### Energy Consumption Over 24 Hours

| Component | Energy Consumption |
|---|---:|
| Sensor Node | 1.349 mJ |
| Value Node | 116.805 mJ |
| Raspberry Pi Broker | 3.141 mJ |
| **Total Without Raspberry Pi** | **121.296 mJ** |

> **Note:** Raspberry Pi energy is calculated but typically ignored because the broker is assumed to have no battery constraints.

---

## 🏆 Conclusion

For this specific batching use case, **CoAP is slightly more energy-efficient overall**:

| Protocol | Total Energy Consumption |
|---|---:|
| CoAP | 119.969 mJ |
| MQTT QoS 0 | 121.296 mJ |

Although CoAP has the lower total energy consumption, **MQTT consumes less energy on the Sensor node specifically**.

---

## 🚀 Proposed Optimization: MQTT-SN

To further reduce energy consumption while preserving a broker-based architecture, the project proposes switching from standard MQTT to **MQTT-SN** (MQTT for Sensor Networks).

### Why MQTT-SN?

- **UDP instead of TCP**: Eliminates the 20-byte TCP header overhead.
- **Topic IDs**: Replaces long topic strings such as `sensors/building1/...` with a 2-byte Topic ID after initial registration.
- **Packet Size Reduction**: Reduces the average publish packet size from approximately 50–100 bytes in MQTT to 35–50 bytes in MQTT-SN.

### Estimated Impact

By reducing packet sizes by approximately **30–50%**, the estimated total network energy consumption drops to:

```text
~84.907 mJ
```

This makes MQTT-SN the most efficient theoretical approach considered in the project.

---

## 📂 Repository Structure

```text
.
├── analysis.ipynb
└── docs/
    ├── IOT_challenge_2_Ex.pdf
    └── IOT_Challenge_ipynb.pdf
```

### Files

| File | Description |
|---|---|
| `analysis.ipynb` | Jupyter Notebook containing the Python code and mathematical models used to calculate energy consumption for both protocols. |
| `docs/IOT_challenge_2_Ex.pdf` | Full project report detailing the problem statement, assumptions, message sizes, and mathematical breakdowns. |
| `docs/IOT_Challenge_ipynb.pdf` | PDF export of the executed Jupyter Notebook. |

---

## 📌 Summary

This project demonstrates that protocol selection and packet structure have a measurable impact on the lifetime of battery-powered IoT systems. While CoAP slightly outperforms MQTT in the evaluated 24-hour scenario, MQTT-SN offers the strongest theoretical optimization by reducing transport and topic overhead.
