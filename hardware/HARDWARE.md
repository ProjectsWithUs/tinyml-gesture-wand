# Hardware Specification & Pinout

## Target MCU
* **Board:** ESP32 DevKit (30-pin) / ESP32-S3 Mini *(Standardized on ESP32-S3 Mini)*

## Pin Mapping (Phase 0–1)
* **MPU6050 (10-DOF Module)**
  * **Pin:** `VCC` -> `3.3V` (Power supply)
  * **Pin:** `GND` -> `GND` (Common ground)
  * **Pin:** `SDA` -> `GPIO 21` on classic DevKit *(Verify ESP32-S3 Mini I2C SDA pin on pinout)*
  * **Pin:** `SCL` -> `GPIO 22` on classic DevKit *(Verify ESP32-S3 Mini I2C SCL pin on pinout)*
* **SSD1306 OLED (Optional / Legacy note)**
  * **Pin:** `SDA / SCL` -> Shared I2C bus

## Power & Safety Notes
* Always verify common `GND` across all modules before powering on.
* Check LiPo polarity with a multimeter prior to connecting to the charging circuit.

---

# Hardware Bill of Materials (BOM), Tools and Software Toolchain

This section defines the components, lab tools and software stack used across `Phase 0` through `Phase 3` of the **TinyML Gesture Wand** project.

## 1. Electronic Components (Bill of Materials)

* **ESP32-S3 Mini Development Board**
  * **Qty:** 1 *(+1 for Phase 3)*
  * **Phase:** Phase 0–3
  * **Purpose & Selection Rationale:** Primary microcontroller. Chosen over classic ESP32 boards for its dual-core Xtensa LX7 CPU, vector instructions for TinyML inference, native Type-C USB, built-in Wi-Fi/BLE/ESP-NOW and compact footprint for the wand enclosure.

* **10-DOF IMU Sensor Module (`MPU6050` + `HMC5883L`/`QMC5883` + `BMP180`)**
  * **Qty:** 1
  * **Phase:** Phase 0–3
  * **Purpose & Selection Rationale:** Primary motion sensor (`3.3V` I2C). The onboard **MPU6050** provides 3-axis linear acceleration (`ax, ay, az`) and 3-axis angular velocity (`gx, gy, gz`) required for gesture telemetry and orientation tracking.

* **USB Type-C Data Transfer Cable**
  * **Qty:** 1
  * **Phase:** Phase 0–3
  * **Purpose & Selection Rationale:** Provides both power and reliable serial data communication between the ESP32-S3 Mini and the host PC for flashing firmware and logging `.csv` datasets.

* **400 / 830-Pin Breadboard**
  * **Qty:** 1
  * **Phase:** Phase 0–1.5
  * **Purpose & Selection Rationale:** Enables solderless prototyping and rapid pin testing on the bench before assembling the permanent wand circuit.

* **Jumper Wires (Male-Male and Female-Male)**
  * **Qty:** Set
  * **Phase:** Phase 0–1.5
  * **Purpose & Selection Rationale:** Connects power (`3.3V`, `GND`), I2C (`SDA`, `SCL`) and test signals between the microcontroller, sensor and breadboard.

* **Tactile Push Button**
  * **Qty:** 1
  * **Phase:** Phase 1–3
  * **Purpose & Selection Rationale:** Acts as a **push-to-sense** trigger. Recording or gesture inference runs only while held down, preventing false triggers during casual movement.

* **LED + 220Ω–330Ω Current-Limiting Resistor**
  * **Qty:** 1
  * **Phase:** Phase 2–3
  * **Purpose & Selection Rationale:** Provides immediate visual status feedback (recording active, gesture recognized or wireless packet status) while protecting the GPIO pin.

* **Active Buzzer**
  * **Qty:** 1
  * **Phase:** Phase 2–3
  * **Purpose & Selection Rationale:** Delivers crisp audio confirmation (short beep) upon gesture recognition without requiring PWM tone generation.

* **Double-Sided Perfboard (`5x5 cm` FR-4)**
  * **Qty:** 2
  * **Phase:** Phase 2–3
  * **Purpose & Selection Rationale:** Replaces the bulky breadboard inside the wand body, providing durable solder joints that withstand rapid swinging without loose connections.

* **`1x40` 180° Female Pin Headers (`2.54 mm`)**
  * **Qty:** 2
  * **Phase:** Phase 2–3
  * **Purpose & Selection Rationale:** Soldered onto the perfboard so the ESP32-S3 Mini and IMU module can be plugged in and removed safely instead of being permanently soldered.

* **ProFuse `3.7V` 1S `350 mAh` 40C LiPo Battery**
  * **Qty:** 1
  * **Phase:** Phase 2–3
  * **Purpose & Selection Rationale:** Compact (`45x25x5 mm`, `10.7 g`) rechargeable power source that fits inside a handheld wand enclosure for untethered operation.

* **TP4056 Type-C `1S` `3.7V` LiPo Charger & Protection Board**
  * **Qty:** 1
  * **Phase:** Phase 2–3
  * **Purpose & Selection Rationale:** Safely charges the LiPo battery via Type-C and provides over-charge, over-discharge and short-circuit protection via `OUT+` / `OUT-` terminals.

* **Slide Switch (`IC205` 180° / `IC206` 90°)**
  * **Qty:** 1
  * **Phase:** Phase 2–3
  * **Purpose & Selection Rationale:** Physical main power switch placed on the `OUT+` line to isolate battery power safely when the wand is not in use.

## 2. Prototyping & Lab Tools

* **Soldering Iron Station & `Proskit 9S001 1.0 mm` Rosin-Core Solder Wire**
  * **Phase:** Phase 2
  * **Purpose & Usage:** Used to solder female headers, the slide switch, push button, LED, buzzer and battery leads onto the perfboard. The 5-core flux inside the wire ensures clean joints without extra paste.

* **Multimeter**
  * **Phase:** Phase 0–3
  * **Purpose & Usage:** Verifies continuity, checks `3.3V` power rails, confirms LiPo battery polarity (`B+` / `B-`) before connection and prevents short circuits after soldering.

* **Benchtop DC Power Supply *(University Lab)***
  * **Phase:** Phase 2
  * **Purpose & Usage:** Used during initial battery-circuit bring-up with current limiting enabled to test power draw safely before running directly on the LiPo cell.

* **Oscilloscope *(University Lab — Optional)***
  * **Phase:** Phase 0, 2
  * **Purpose & Usage:** Inspects I2C `SDA`/`SCL` signal integrity and checks mechanical push-button bounce (`debouncing`) if hardware timing issues occur.

* **Heat-Shrink Tubing / Electrical Tape / Hot Glue**
  * **Phase:** Phase 2
  * **Purpose & Usage:** Insulates exposed solder joints (especially battery terminals) and rigidly fixes the IMU module inside the wand housing so sensor axes do not shift during motion.

## 3. Software & Development Toolchain

* **VS Code + PlatformIO (or Arduino IDE)**
  * **Phase:** Phase 0–3
  * **Purpose & Role in Workflow:** Primary embedded C/C++ development environment used to compile, flash and debug firmware on the ESP32-S3 Mini.

* **Git & GitHub (`ProjectsWithUs/tinyml-gesture-wand`)**
  * **Phase:** Phase 0–3
  * **Purpose & Role in Workflow:** Version control and team collaboration workflow using feature branches and pull requests (`firmware/`, `hardware/`, `logs/`, `docs/`, `web/`).

* **Python 3 (`pyserial`, `pandas`, `matplotlib`)**
  * **Phase:** Phase 0–1
  * **Purpose & Role in Workflow:** Captures timestamped serial telemetry (`100 Hz`) into structured `.csv` files under `logs/` and plots idle sensor drift/bias.

* **Edge Impulse Studio**
  * **Phase:** Phase 1
  * **Purpose & Role in Workflow:** Cloud TinyML workflow used to window time-series IMU data, extract spectral features, train a neural network classifier and export an `int8`-quantized C++ inference library.

* **Google Chrome / Microsoft Edge (`Web Serial API`) + `Three.js`**
  * **Phase:** Phase 1.5
  * **Purpose & Role in Workflow:** Renders a real-time 3D wand orientation and gesture dashboard directly in the browser over USB serial without requiring a local backend server.

* **ESP-NOW & Wi-Fi Stack (`esp_now.h`, `WiFi.h`)**
  * **Phase:** Phase 3
  * **Purpose & Role in Workflow:** Built-in Espressif wireless protocol enabling low-latency peer-to-peer packet transmission with `CRC8` validation between two devices without a router.
