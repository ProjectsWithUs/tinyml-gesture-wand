# Hardware Specification & Pinout

## Target MCU
- **Board:** ESP32 DevKit (30-pin) / ESP32-S3 Super Mini *(Standardized on ESP32-S3 Super Mini)*

## Pin Mapping (Phase 0–1)
- **MPU6050 (`GY-521` 6-Axis IMU)**
  - **Pin:** `VCC` -> `3.3V` (Power supply)
  - **Pin:** `GND` -> `GND` (Common ground)
  - **Pin:** `SDA` -> `GPIO 21` on classic DevKit *(Verify ESP32-S3 Super Mini I2C SDA pin on pinout)*
  - **Pin:** `SCL` -> `GPIO 22` on classic DevKit *(Verify ESP32-S3 Super Mini I2C SCL pin on pinout)*
- **SSD1306 OLED (Optional / Legacy note)**
  - **Pin:** `SDA / SCL` -> Shared I2C bus

## Power & Safety Notes
- Always verify common `GND` across all modules before powering on.
- Check LiPo polarity with a multimeter prior to connecting to the charging circuit (`B+` / `B-`).
- Insulate exposed solder joints and battery leads with heat-shrink tubing before closing the enclosure.

---

# Hardware Bill of Materials (BOM), Tools and Software Toolchain

This section defines the components, lab tools and software stack used across `Phase 0` through `Phase 3` of the **TinyML Gesture Wand** project.

## 1. Electronic Components (Bill of Materials)

- **ESP32-S3 Super Mini Development Board (`ESP32S3FH4R2`)**
  - **Qty:** 2 *(1 per wand — covers Phase 0–3 including Phase 3 dual-wand duel mode)*
  - **Phase:** Phase 0–3
  - **Purpose & Selection Rationale:** Primary microcontroller (`22.52 × 18 mm`). Features a dual-core 32-bit processor (up to `240 MHz`), `4 MB` Flash, `400 KB` SRAM, `384 KB` ROM, native Type-C USB, built-in Wi-Fi/BLE 5.0/ESP-NOW and an ultra-compact footprint ideal for the wand enclosure. Male header pins are soldered to the board so it remains removable and reusable via female headers.

- **MPU6050 6-Axis IMU Sensor Module (`GY-521`)**
  - **Qty:** 2 *(1 per wand)*
  - **Phase:** Phase 0–3
  - **Purpose & Selection Rationale:** Primary motion sensor (`3–5V` I2C, `20 × 15 mm`). Provides 3-axis linear acceleration (`ax, ay, az`) and 3-axis angular velocity (`gx, gy, gz`) required for gesture telemetry and orientation tracking without unnecessary compass or barometer complexity.

- **USB Type-C to USB-A Fast Charge & Data Cable (`1 m`)**
  - **Qty:** 2
  - **Phase:** Phase 0–3
  - **Purpose & Selection Rationale:** Provides both power and reliable serial data communication between the ESP32-S3 Super Mini and the host PC for flashing firmware and logging `.csv` datasets.

- **400 / 830-Pin Breadboard**
  - **Qty:** 1 *(Already owned)*
  - **Phase:** Phase 0–1.5
  - **Purpose & Selection Rationale:** Enables solderless prototyping and rapid pin testing on the bench before assembling the permanent wand circuit.

- **Jumper Wires (Male-Male and Female-Male)**
  - **Qty:** Set *(Already owned)*
  - **Phase:** Phase 0–1.5
  - **Purpose & Selection Rationale:** Connects power (`3.3V`, `GND`), I2C (`SDA`, `SCL`) and test signals between the microcontroller, sensor and breadboard.

- **Tactile Push Button**
  - **Qty:** 1 *(Already owned)*
  - **Phase:** Phase 1–3
  - **Purpose & Selection Rationale:** Acts as a **push-to-sense** trigger. Recording or gesture inference runs only while held down, preventing false triggers during casual movement.

- **LED + 220Ω–330Ω Current-Limiting Resistor**
  - **Qty:** 1 *(Already owned)*
  - **Phase:** Phase 2–3
  - **Purpose & Selection Rationale:** Provides immediate visual status feedback (recording active, gesture recognized or wireless packet status) while protecting the GPIO pin.

- **Active Buzzer**
  - **Qty:** 1 *(Already owned)*
  - **Phase:** Phase 2–3
  - **Purpose & Selection Rationale:** Delivers crisp audio confirmation (short beep) upon gesture recognition without requiring PWM tone generation.

- **Double-Sided Epoxy Perfboard (`2x8 cm` & `3x7 cm`)**
  - **Qty:** 2 × `2x8 cm` and 2 × `3x7 cm` *(1 board per wand, extras kept as spares)*
  - **Phase:** Phase 2–3
  - **Purpose & Selection Rationale:** Replaces the bulky breadboard inside the wand body, providing durable solder joints that withstand rapid swinging without loose connections. Narrow widths fit cleanly inside handheld enclosures.

- **`1x40` 180° Female Pin Headers (`2.54 mm`)**
  - **Qty:** 2
  - **Phase:** Phase 2–3
  - **Purpose & Selection Rationale:** Soldered onto the perfboard so the ESP32-S3 Super Mini and MPU6050 modules can be plugged in and removed safely instead of being permanently soldered, allowing full reuse in future projects.

- **ProFuse `3.7V` 1S `1050 mAh` 40C LiPo Battery**
  - **Qty:** 2 *(1 per wand)*
  - **Phase:** Phase 2–3
  - **Purpose & Selection Rationale:** High-capacity rechargeable power source for untethered wand operation. Offers significantly longer runtime under active Wi-Fi/BLE use and pairs well with the `~1 A` default charging current of the TP4056 board.

- **TP4056 `3.7V` Type-C LiPo Charger & Protection Board**
  - **Qty:** 2 *(1 per wand)*
  - **Phase:** Phase 2–3
  - **Purpose & Selection Rationale:** Safely charges the `1S` LiPo battery via Type-C and provides over-charge, over-discharge and short-circuit protection (`DW01` + `8205A` chips) via `OUT+` / `OUT-` terminals.

- **2-Position Slide Switch (Straight `180°` & `SK-12D07` `90°`)**
  - **Qty:** 2 of each type
  - **Phase:** Phase 2–3
  - **Purpose & Selection Rationale:** Physical main power switch placed on the `OUT+` line to isolate battery power safely when the wand is not in use. Both straight and right-angle orientations are stocked to match the final enclosure layout.

- **`22 AWG` Silicone Hook-Up Wire (`1 m`)**
  - **Qty:** 1 m *(Black)*
  - **Phase:** Phase 2–3
  - **Purpose & Selection Rationale:** Flexible, heat-resistant silicone wire used for high-current power paths between the LiPo battery, TP4056 module, slide switch and perfboard.

- **164-Piece Colored Heat-Shrink Tubing Assortment**
  - **Qty:** 1 Set
  - **Phase:** Phase 2–3
  - **Purpose & Selection Rationale:** Multiple diameters and colors to insulate exposed solder joints, battery terminals and switch leads securely against short circuits.

## 2. Prototyping & Lab Tools

- **Soldering Iron Station *(Already owned)* & Rosin-Core Solder Wire**
  - **Phase:** Phase 2
  - **Purpose & Usage:** Used to solder male headers to the ESP32-S3 Super Mini and MPU6050, plus female headers, the slide switch, push button, LED, buzzer and battery leads onto the perfboard.

- **Multimeter *(University Lab)***
  - **Phase:** Phase 0–3
  - **Purpose & Usage:** Verifies continuity, checks `3.3V` power rails, confirms LiPo battery polarity (`B+` / `B-`) before connection and prevents short circuits after soldering.

- **Benchtop DC Power Supply *(University Lab)***
  - **Phase:** Phase 2
  - **Purpose & Usage:** Used during initial battery-circuit bring-up with current limiting enabled to test power draw safely before running directly on the LiPo cell.

- **Oscilloscope *(University Lab — Optional)***
  - **Phase:** Phase 0, 2
  - **Purpose & Usage:** Inspects I2C `SDA`/`SCL` signal integrity and checks mechanical push-button bounce (`debouncing`) if hardware timing issues occur.

- **Electrical Tape / Hot Glue**
  - **Phase:** Phase 2
  - **Purpose & Usage:** Provides secondary mechanical strain relief and rigidly fixes the IMU module inside the wand housing so sensor axes do not shift during motion.

## 3. Software & Development Toolchain

- **VS Code + PlatformIO (or Arduino IDE)**
  - **Phase:** Phase 0–3
  - **Purpose & Role in Workflow:** Primary embedded C/C++ development environment used to compile, flash and debug firmware on the ESP32-S3 Super Mini.

- **Git & GitHub (`ProjectsWithUs/tinyml-gesture-wand`)**
  - **Phase:** Phase 0–3
  - **Purpose & Role in Workflow:** Version control and team collaboration workflow using feature branches and pull requests (`firmware/`, `hardware/`, `logs/`, `docs/`, `web/`).

- **Python 3 (`pyserial`, `pandas`, `matplotlib`)**
  - **Phase:** Phase 0–1
  - **Purpose & Role in Workflow:** Captures timestamped serial telemetry (`100 Hz`) into structured `.csv` files under `logs/` and plots idle sensor drift/bias.

- **Edge Impulse Studio**
  - **Phase:** Phase 1
  - **Purpose & Role in Workflow:** Cloud TinyML workflow used to window time-series IMU data, extract spectral features, train a neural network classifier and export an `int8`-quantized C++ inference library.

- **Google Chrome / Microsoft Edge (`Web Serial API`) + `Three.js`**
  - **Phase:** Phase 1.5
  - **Purpose & Role in Workflow:** Renders a real-time 3D wand orientation and gesture dashboard directly in the browser over USB serial without requiring a local backend server.

- **ESP-NOW & Wi-Fi Stack (`esp_now.h`, `WiFi.h`)**
  - **Phase:** Phase 3
  - **Purpose & Role in Workflow:** Built-in Espressif wireless protocol enabling low-latency peer-to-peer packet transmission with `CRC8` validation between two devices without a router.
