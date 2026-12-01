# SENTRY-MED

Smart Emergency Nurse and Doctor Readiness System

## Project Overview
SENTRY-MED is a proposed IoT-based healthcare monitoring system designed to track medical personnel availability, indoor location, and emergency response time in hospital emergency departments.

The system integrates Bluetooth Low Energy (BLE), Face Recognition, and digital patient triage into a centralized monitoring platform.

## Key Features
- BLE-based indoor localization
- RSSI-based distance estimation
- Trilateration positioning algorithm
- Face Recognition authentication
- Smart Wearable Tag
- Multi-level patient triage system
- Automated response time tracking
- Real-time monitoring dashboard

## Technologies Used
| Technology | Purpose |
|---|---|
| ESP32 | Embedded system and IoT gateway |
| ESP32-CAM | Image acquisition |
| Bluetooth Low Energy | Wireless indoor positioning |
| RSSI | Distance estimation |
| Trilateration | Position estimation |
| Face Recognition | Identity authentication |
| MQTT | IoT data communication |
| Wi-Fi | Wireless connectivity |
| Database | Activity and response time logging |

## Proposed System Workflow
1. Medical personnel authenticate using Face Recognition.
2. Smart Wearable Tags transmit BLE signals.
3. The system processes RSSI data using Trilateration.
4. Patient triage buttons trigger response time recording.
5. Location and response time data are transmitted to the server.
6. The monitoring dashboard displays personnel availability and activity.

## System Architecture
- Hardware Layer
- Middleware Layer
- Software Layer

## Project Status
System design and research proposal for the Student Creativity Program (PKM-KC).

## Documentation
[View Project Proposal](SENTRY%20MED.pdf)
