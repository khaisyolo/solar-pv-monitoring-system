# Solar PV Monitoring System with Data Analytics and Fault Detection

Real-time IoT-based Solar Photovoltaic (PV) Monitoring System integrating embedded systems, edge computing, telemetry analytics, and fault detection.

## Project Overview

This project was developed as part of the CEG3001 Capstone Project at Singapore Institute of Technology.

The system monitors real-time photovoltaic electrical behaviour using IoT sensing, MQTT communication, edge analytics, and dashboard visualisation. The platform is capable of collecting voltage, current, and power telemetry from solar panels while performing rule-based and machine learning-based anomaly analysis.

The project demonstrates how low-cost embedded hardware and edge computing can improve visibility and fault detection capability in small-scale solar PV installations.

---

## Key Features

- Real-time photovoltaic telemetry monitoring
- ESP32-based sensing node
- MQTT communication pipeline
- Edge analytics using Raspberry Pi 5
- Node-RED telemetry processing
- InfluxDB time-series database
- Grafana monitoring dashboard
- Rule-based fault detection
- Machine learning anomaly detection
- Local edge processing without cloud dependency

---

## System Architecture

The system consists of:

### Physical Sensing Layer
- ESP32 microcontroller
- Dual INA219 power sensors
- Solar photovoltaic panels

### Edge Processing Layer
- Raspberry Pi 5
- MQTT Broker (Mosquitto)
- Node-RED
- Python anomaly detection scripts

### Monitoring Layer
- InfluxDB
- Grafana dashboard visualisation

---

## Overall Architecture Diagram

<img width="935" height="471" alt="image" src="https://github.com/user-attachments/assets/b13740e4-61f3-47a6-ba3f-8a5a5b17e4d9" />


---

## Hardware Integration

<img width="1885" height="1014" alt="image" src="https://github.com/user-attachments/assets/e46c0c73-3a7f-4e79-bf00-2c856bee9c82" />


---

## Network Architecture

<img width="2380" height="1138" alt="image" src="https://github.com/user-attachments/assets/7c9ff4f2-b800-42db-8839-3d83c75a6b82" />

---

## Dashboard Visualisation

<img width="1653" height="897" alt="image" src="https://github.com/user-attachments/assets/f225e0f0-76bd-4094-8556-be05e2589381" />


The Grafana dashboard displays:
- Voltage telemetry
- Current telemetry
- Power output
- Panel health indicators
- Fault detection status
- Historical telemetry trends

---

## Data Pipeline

1. ESP32 collects telemetry from INA219 sensors
2. Data transmitted via MQTT over Wi-Fi
3. Raspberry Pi 5 receives telemetry
4. Node-RED processes JSON payloads
5. InfluxDB stores time-series data
6. Python analytics perform anomaly detection
7. Grafana visualises telemetry and system health

---

## Machine Learning Integration

The project explored unsupervised machine learning models for photovoltaic anomaly detection:

- Isolation Forest
- Local Outlier Factor (LOF)
- One-Class SVM (OCSVM)
- Autoencoder Neural Network

The models were combined using ensemble anomaly scoring to analyse abnormal photovoltaic behaviour patterns.

Machine learning operated as a supporting analytics layer, while operational fault detection relied primarily on deterministic rule-based logic.

---

## Technologies Used

### Hardware
- ESP32
- Raspberry Pi 5
- INA219 Power Sensors
- Solar Panels
- OLED Display

### Software
- Python
- MQTT
- Node-RED
- InfluxDB
- Grafana

### Machine Learning
- TensorFlow
- Scikit-learn
- Autoencoder
- Isolation Forest
- LOF
- OCSVM

---

## Project Demonstration

https://youtu.be/Fm4rd8FmTjw

---

## Outdoor Deployment

The prototype system was deployed outdoors for real telemetry acquisition and validation under natural solar conditions.

The deployment validated:
- real-time telemetry transmission
- edge analytics
- dashboard responsiveness
- anomaly detection capability
- end-to-end system integration

---

## Future Improvements

Potential future improvements include:
- lower-power edge platform replacement
- fully embedded edge analytics
- additional environmental sensors
- long-term deployment studies
- cloud integration
- predictive maintenance analytics

---

## Author

Mohamad Khair Bin Salim  
Bachelor of Engineering with Honours in Computer Engineering  
Singapore Institute of Technology
