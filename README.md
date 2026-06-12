# ESP32 Low-Power BLE Sensor Node

A highly efficient IoT sensor node built using the ESP32 microcontroller and a Time-of-Flight (ToF) distance sensor. The system optimizes power consumption and transmits real-time data over Bluetooth Low Energy.

## 🚀 Key Features
* **Deep Sleep Optimization:** Minimizes battery consumption using ESP32 deep sleep states and RTC memory retention.
* **I2C Protocol:** Reliable peripheral communication to fetch precise distance data from the ToF sensor.
* **BLE Transmission:** Wireless data broadcasting using custom Bluetooth Low Energy GATT Notify services.
* **Mobile Monitoring:** Custom-built Android app for data visualization and live monitoring.

## 🛠️ Hardware & Software Components
* **Hardware:** ESP32 Development Board, ToF Distance Sensor (e.g., VL53L0X)
* **Firmware IDE:** Arduino IDE / PlatformIO
* **Mobile Platforms:** MIT App Inventor (Android Client) & Nordic nRF Connect (Diagnostic Testing)

## 🔌 Circuit Connection (I2C)
* **Sensor VCC** ➡️ ESP32 **3.3V**
* **Sensor GND** ➡️ ESP32 **GND**
* **Sensor SDA** ➡️ ESP32 **GPIO 21**
* **Sensor SCL** ➡️ ESP32 **GPIO 22**

## 📲 Testing with Nordic nRF Connect App
1. Download and open the **nRF Connect** app on your Android device.
2. Enable **Bluetooth** and **Location** services.
3. Tap **Scan** to find the device named **ESP32_BLE**.
4. Click **Connect** to pair with the ESP32 node.
5. Expand the **GATT Services**, find the Characteristic, and enable **Notify** (the triple-arrow icon) to stream live sensor data.

## 📂 Repository Structure
1. `ESP32_Code.ino` - Core firmware code for Arduino IDE.
2. `Mobile_App.apk` - Compiled Android application package.
3. `README.md` - Setup guide and project specifications.
