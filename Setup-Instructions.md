# Setup Instructions

## 1. Install Arduino IDE & Libraries
- Install **Arduino IDE**
- Add **ESP32 board support** via Board Manager URL: https://dl.espressif.com/dl/package_esp32_index.json
- Install required libraries:
- quirc (for ESP32 QR decoding)
- esp32-camera

---

## 2. Upload Arduino Code
- Select **Arduino Uno** board
- Choose correct COM port
- Upload `arduinocode.ino`

---

## 3. Upload ESP32-CAM Code
- Select **ESP32 Wrover Module**
- Set Partition Scheme to "Huge APP"
- Flash at 115200 baud

---

## 4. Power & Test
- Power both boards
- Connect to **ESP32-CAM Wi-Fi AP** (`ESP32-CAM / helloesp32cam`)
- Open `http://192.168.1.1` in a browser
- Test QR scanning
