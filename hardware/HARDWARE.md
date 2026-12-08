# Hardware Specification & Pinout

## Target MCU
- **Board:** ESP32 DevKit (30-pin) / ESP32-S3

## Pin Mapping (Phase 0–1)
| Component | Pin | ESP32 GPIO | Protocol / Notes |
| :--- | :--- | :--- | :--- |
| MPU6050 | VCC | 3.3V | Power supply |
| MPU6050 | GND | GND | Common ground |
| MPU6050 | SDA | GPIO 21 | I2C Data |
| MPU6050 | SCL | GPIO 22 | I2C Clock |
| SSD1306 OLED | SDA / SCL | GPIO 21 / 22 | Shared I2C bus |

## Power & Safety Notes
- Always verify common GND across all modules before powering on.
- Check LiPo polarity with a multimeter prior to connecting to the charging circuit.
