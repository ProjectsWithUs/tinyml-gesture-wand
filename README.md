# TinyML Gesture Wand

On-device IMU gesture recognition wand powered by **ESP32** and **TinyML**, featuring wireless telemetry and real-time 3D web visualization.

## Repository Structure
- `firmware/` — Embedded C/C++ source code (sensor acquisition,TinyML inference,wireless protocols)
- `hardware/` — Pinout mappings,schematics,BOM and wiring documentation
- `logs/` — Timestamped serial telemetry and validation datasets (`.csv` / `.txt`)
- `docs/` — Phase notes,architecture decisions and demo media
- `web/` — Real-time browser-based 3D orientation & gesture visualizer

## Roadmap
- [ ] **Phase 0:** I2C IMU (`MPU6050`) acquisition & timestamped telemetry logging
- [ ] **Phase 1:** Dataset collection, Edge Impulse TinyML training & on-device inference
- [ ] **Phase 1.5:** Live 3D web visualizer (Web Serial / WebSocket) 
- [ ] **Phase 2:** Portable enclosure, LiPo power management, LED & buzzer feedback
- [ ] **Phase 3:** Wireless duel mode (BLE / ESP-NOW with CRC packet validation)
