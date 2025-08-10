# Software Overview

## Arduino Code

### Main Responsibilities
- Line following using IR sensors
- Detect intersections
- Request QR scan from ESP32-CAM
- Receive size classification ("S", "M", "L") and store in counters
- Navigate to appropriate rack
- Lift motor control for pick and place

### Key Functions
- `loop()` → Runs line-following until intersection; calls sorting modules.
- `IntersectionModule()` → Decides turns or triggers QR scan.
- `QRdata()` → Waits for QR scan result from ESP32-CAM.
- `sortingRK()` / `sortingCRK()` → Handles rack navigation logic.
- `liftup()` / `liftdown()` → Moves lift based on ultrasonic readings.
- `resetArduino()` → Uses watchdog to reset after job completion.

---

## ESP32-CAM Code

### Main Responsibilities
- Act as a Wi-Fi Access Point
- Host a web page with live video stream
- Continuously read QR codes when not streaming
- Send decoded QR results to Arduino via Serial

### Key Functions
- `startCameraWebServer()` → Initializes HTTP server & stream server
- `QRCodeReader()` → FreeRTOS task that decodes QR continuously
- `dumpData()` → Stores decoded QR payload into a global variable
- `/getqrcodeval` endpoint → Returns QR result to client
- `/action` endpoint → Controls LED flash and clears QR result

---

## Libraries Used
### Arduino
- avr/wdt.h (Watchdog)
- Standard Arduino I/O functions

### ESP32-CAM
- `esp_camera.h`
- `quirc` (QR decoding)
- `WiFi.h`
- `esp_http_server.h`
- `esp32-hal-ledc.h`
