# Hardware Setup

## Components List
- Arduino Uno
- ESP32-CAM (AI Thinker)
- L298 Motor Driver
- Lift Motor Driver
- DC Motors (for movement)
- Stepper/DC motor for lift
- IR Line Sensors (x2)
- Ultrasonic Sensors (x2)
- Jumper Wires, Breadboard
- Power Supply/Battery

---

## Wiring & Connection Diagram
![Connection Diagram](images/connection-diagram.png)

---

## Arduino Pin Mapping
| Component                     | Arduino Pin | Notes |
|--------------------------------|-------------|-------|
| Motor A IN1                    | D8          | Direction control |
| Motor A IN2                    | D9          | Direction control |
| Motor B IN3                    | D6          | Direction control |
| Motor B IN4                    | D7          | Direction control |
| Motor A ENA (PWM)               | D10         | Speed control |
| Motor B ENB (PWM)               | D5          | Speed control |
| Lift Motor ENB (PWM)            | D11         | Speed control |
| Lift Motor IN3                  | D13         | Direction |
| Lift Motor IN4                  | D12         | Direction |
| IR Left Sensor                  | D3          | Digital input |
| IR Right Sensor                 | D2          | Digital input |
| Ultrasonic Front TRIG           | A0 (14)     | Trigger |
| Ultrasonic Front ECHO           | A1 (15)     | Echo |
| Ultrasonic Lift TRIG            | D19         | Trigger |
| Ultrasonic Lift ECHO            | D18         | Echo |

---

## ESP32-CAM Pin Mapping
| Signal       | GPIO |
|--------------|------|
| PWDN         | 32   |
| RESET        | -1   |
| XCLK         | 0    |
| SIOD         | 26   |
| SIOC         | 27   |
| Y9           | 35   |
| Y8           | 34   |
| Y7           | 39   |
| Y6           | 36   |
| Y5           | 21   |
| Y4           | 19   |
| Y3           | 18   |
| Y2           | 5    |
| VSYNC        | 25   |
| HREF         | 23   |
| PCLK         | 22   |

---

## Power Considerations
- Motors should have a dedicated power supply to avoid voltage drops affecting the Arduino or ESP32-CAM.
- ESP32-CAM requires **5V (recommended)** via its 5V pin, but be cautious about heat and brownout resets.
