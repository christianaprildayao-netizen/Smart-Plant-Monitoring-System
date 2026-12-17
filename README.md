# Smart Plant Monitoring System (ESP32 + ESP-IDF + FreeRTOS)

## Board & Pinout (Starting Point - Verify Board Datasheet)
- DHT22: DATA -> GPIO13 (with pull-up if needed), VCC -> 3.3V, GND -> GND
- Capacitive Soil Moisture Sensor: AOUT -> GPIO34 (ADC1), VCC -> compatible supply, GND -> GND (common ground)

## Soil Moisture States & Alert Policy
- States: DRY, NORMAL, WET (calibrated from dry/wet soil references; adjust per plant/soil as needed)
- Sampling interval: 5s default; confirm state transition across 3 successive valid readings; at least 15-minute cool-down for repeated identical alerts
- Required payload fields: device/plant ID, temperature, relative humidity, soil moisture status, timestamp, notification reason

## Channel Access Checklist
- [ ] Gmail (SMTP / App Password)
- [ ] WhatsApp API
- [ ] Telegram Bot API
- [ ] X API
