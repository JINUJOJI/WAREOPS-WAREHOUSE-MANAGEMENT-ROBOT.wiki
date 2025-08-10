# Troubleshooting

## Common Issues
### Camera init failed
- Check wiring
- Ensure ESP32-CAM is getting enough power

### Motors not moving
- Check motor driver connections
- Verify PWM pins in code match wiring

### QR scan returns "Decoding FAILED"
- Ensure good lighting
- Use clear, high-contrast QR codes

---

## Tips
- Use a separate power source for motors
- Keep ESP32-CAM antenna unobstructed
- Use pull-up resistors on I2C lines if needed
