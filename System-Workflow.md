# System Workflow

## Communication Flow
1. **Arduino** detects intersection → Sends signal to ESP32-CAM to start QR scan.
2. **ESP32-CAM** scans QR code and decodes it.
3. **ESP32-CAM** sends result ("S", "M", or "L") to Arduino via Serial.
4. **Arduino** stores the result and adjusts navigation path accordingly.
5. Robot moves to rack location and performs lift operation.

---

## Process Diagram
![workflow](https://i.postimg.cc/wx1Ncm4D/START-3.png)

---

## Example Scenario
- Object detected at intersection
- QR result = "M" (Medium)
- Arduino sets `rkcounter = 2`
- Robot navigates to rack position 2
- Lift raises, places item, lowers, and returns to path
