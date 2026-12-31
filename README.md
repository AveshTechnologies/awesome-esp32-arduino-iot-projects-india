# Awesome ESP32, Arduino, ESP8266 & Raspberry Pi IoT Projects (India)

A curated, engineering-first reference list of **bench-tested IoT, Embedded Systems, Robotics, AgriTech, Industrial IoT (IIoT), and Edge AIoT hardware projects** with real sensor combinations, microcontroller recommendations, and Indian B.Tech / Diploma final-year build feasibility.

Maintained by **[Avesh Technologies](https://aveshtech.in)** (Mohali / Chandigarh, India).
Browse all **192 complete hardware builds with BOMs, circuit diagrams & Viva packs** at **[aveshtech.in/projects](https://aveshtech.in/projects/)**.

---

## Quick Platform Selection Guide

| Microcontroller | Best Used For | Typical Sensor / Bus Interfaces | Project Hub |
| :--- | :--- | :--- | :--- |
| **ESP32** | Wi-Fi + BLE IoT, MQTT dashboards, dual-core FFT, RS485 Modbus, multi-sensor nodes | I2C, SPI, UART2, 12-bit ADC, Wi-Fi, BLE | [92 ESP32 Projects](https://aveshtech.in/projects/esp32/) |
| **Arduino Uno / Nano / Mega** | Robotics, motor control, PID control rigs, 5V sensor interfacing, TFT/servo projects | 5V GPIO, PWM, I2C, SPI, Hardware Timers | [65 Arduino Projects](https://aveshtech.in/projects/arduino/) |
| **ESP8266 NodeMCU** | Budget Wi-Fi relays, overhead water tank pumps, LPG gas alerts, Blynk telemetry | Wi-Fi, I2C, SPI, 1x ADC | [29 ESP8266 Projects](https://aveshtech.in/projects/esp8266/) |
| **Raspberry Pi 4 / Zero 2 W** | Offline OpenCV vision (ANPR, Face ID, PPE YOLO), offline voice AI, RTL-SDR | CSI Camera, HDMI, USB 3.0, Linux Python | [12 Raspberry Pi Projects](https://aveshtech.in/projects/raspberry-pi/) |

> Full comparison guide: [ESP32 vs Arduino vs Raspberry Pi for College Projects](https://aveshtech.in/guides/esp32-vs-arduino-vs-raspberry-pi-college-projects/)

---

## Top 20 Flagship 3D-Enclosed IoT Project Kits (India — 2-Tier Pricing)

Browse & filter all 20 kits by engineering branch and budget at **[aveshtech.in/top-20-iot-kits/](https://aveshtech.in/top-20-iot-kits/)** (also available as clean Markdown specs via [llms.txt](https://aveshtech.in/llms.txt)).

> Free Pan-India Shipping on Orders ₹999+ (₹99 flat below ₹999) | ₹249 Partial COD Available | GST Invoice Provided | Pre-Dispatch WhatsApp Bench-Test Video

| SKU | Kit Title | MCU | DIY Kit (3D-Enclosed) | Assembled (+₹899) |
| :--- | :--- | :--- | ---: | ---: |
| `AV-AG01` | [ESP32 Smart Irrigation & Capacitive Soil Moisture Automation Project Kit](https://aveshtech.in/projects/esp32-smart-irrigation-soil-moisture-kit/) | ESP32 | ₹3,899 | ₹4,798 |
| `AV-SH02` | [ESP32 4-Channel Voice & App Smart Home Automation Kit (Alexa & Google Home)](https://aveshtech.in/projects/esp32-4-channel-smart-home-automation-kit/) | ESP32 | ₹3,499 | ₹4,398 |
| `AV-EN03` | [IoT Smart Electricity Energy Meter Kit with Indian Tariff Billing (ESP32 + PZEM-004T)](https://aveshtech.in/projects/iot-smart-energy-meter-esp32-pzem-004t-kit/) | ESP32 | ₹4,499 | ₹5,398 |
| `AV-HC04` | [IoT Patient Health Monitoring System Kit Heart Rate SpO2 & Temp (ESP32 + MAX30102)](https://aveshtech.in/projects/iot-patient-health-monitoring-esp32-max30102-kit/) | ESP32 | ₹3,499 | ₹4,398 |
| `AV-WM05` | [IoT Waterproof Overhead Water Tank Level Monitor & Auto Pump Controller Kit (ESP32)](https://aveshtech.in/projects/iot-water-level-monitor-auto-pump-esp32-kit/) | ESP32 | ₹3,499 | ₹4,398 |
| `AV-SC06` | [ESP32-CAM Smart Security Camera & WiFi Video Doorbell Kit with Telegram Alerts](https://aveshtech.in/projects/esp32-cam-smart-video-doorbell-security-kit/) | ESP32-CAM | ₹3,799 | ₹4,698 |
| `AV-AQ07` | [IoT Air Quality Monitoring System PM2.5 PM10 & Gas Sensor Kit (ESP32 + PMS5003)](https://aveshtech.in/projects/iot-air-quality-monitoring-pm25-esp32-pms5003-kit/) | ESP32 | ₹7,499 | ₹8,398 |
| `AV-WX08` | [IoT Weather Monitoring Station Kit Temp Humidity Pressure & Rain (ESP32 + BMP280)](https://aveshtech.in/projects/iot-weather-monitoring-station-esp32-bmp280-kit/) | ESP32 | ₹3,299 | ₹4,198 |
| `AV-PK09` | [IoT Smart Car Parking System Kit with 4 Slots Automated Boom Gate & Web App (ESP32)](https://aveshtech.in/projects/iot-smart-car-parking-system-esp32-kit/) | ESP32 | ₹3,599 | ₹4,498 |
| `AV-VT10` | [4G LTE GPS Vehicle Tracker & Automatic Accident Detection SOS Kit (ESP32 + Jio SIM)](https://aveshtech.in/projects/4g-gps-vehicle-tracker-accident-sos-esp32-kit/) | ESP32 | ₹5,499 | ₹6,398 |
| `AV-SW11` | [IoT Smart Dustbin Project Kit with Ultrasonic Fill Level & Metal Servo Lid (ESP32)](https://aveshtech.in/projects/iot-smart-dustbin-ultrasonic-esp32-kit/) | ESP32 | ₹3,399 | ₹4,298 |
| `AV-GS12` | [IoT LPG Gas Leakage Detector & Auto Exhaust Fan Cutoff Kit with Telegram Alert (ESP32)](https://aveshtech.in/projects/iot-lpg-gas-leakage-detector-esp32-mq6-kit/) | ESP32 | ₹3,299 | ₹4,198 |
| `AV-AT13` | [RFID Smart Attendance System Kit with Instant Google Sheets Cloud Sync (ESP32 + RC522)](https://aveshtech.in/projects/rfid-attendance-system-esp32-google-sheets-kit/) | ESP32 | ₹2,999 | ₹3,898 |
| `AV-DL14` | [Smart Keyless Door Lock Project Kit with RFID Keypad & 12V Solenoid Deadbolt (ESP32)](https://aveshtech.in/projects/smart-door-lock-rfid-keypad-esp32-kit/) | ESP32 | ₹4,099 | ₹4,998 |
| `AV-FR15` | [IoT Fire Smoke Alarm & Automatic Water Sprinkler System Kit (ESP32 + Flame & MQ-2)](https://aveshtech.in/projects/iot-fire-smoke-automatic-sprinkler-esp32-kit/) | ESP32 | ₹3,499 | ₹4,398 |
| `AV-WQ16` | [IoT Water Quality Monitoring System Kit pH TDS Turbidity & Temperature (ESP32)](https://aveshtech.in/projects/iot-water-quality-monitoring-ph-tds-esp32-kit/) | ESP32 | ₹6,199 | ₹7,098 |
| `AV-SL17` | [Dual-Axis Smart Solar Tracker Project Kit with IoT Power Monitoring (ESP32 + INA219)](https://aveshtech.in/projects/dual-axis-smart-solar-tracker-esp32-ina219-kit/) | ESP32 | ₹4,699 | ₹5,598 |
| `AV-WS18` | [IoT Elderly Fall Detection & Women Safety GPS SOS Wearable Device Kit (ESP32 + MPU6050)](https://aveshtech.in/projects/iot-fall-detection-women-safety-sos-esp32-kit/) | ESP32 | ₹3,799 | ₹4,698 |
| `AV-AI19` | [Edge AI TinyML Predictive Maintenance Motor Vibration & Fault Detection Kit (ESP32-S3)](https://aveshtech.in/projects/edge-ai-tinyml-predictive-maintenance-esp32-s3-kit/) | ESP32-S3 | ₹3,999 | ₹4,898 |
| `AV-LR20` | [Solar Powered Long Range LoRa Smart Agriculture Sensor Kit 865MHz India (ESP32 + SX1276)](https://aveshtech.in/projects/solar-lora-smart-agriculture-865mhz-india-esp32-kit/) | ESP32 | ₹6,899 | ₹7,798 |

---

## 1. Smart Home & Automation

| Project | MCU | Key Hardware / Sensors | Difficulty | Build Details |
| :--- | :--- | :--- | :--- | :--- |
| Voice & App Controlled 4-Channel Smart Home Relay | ESP32 | 4-Ch 10A Opto-Relay, Hi-Link HLK-PM01 PSU, Manual Override | Beginner | [Project Page](https://aveshtech.in/projects/esp32-voice-app-4ch-smart-home-relay/) |
| Wi-Fi Smart Door Lock with RFID & Keypad | ESP32 | MFRC522 RFID, 4x4 Keypad, 16x2 I2C LCD, 12V Solenoid | Intermediate | [Project Page](https://aveshtech.in/projects/wifi-smart-door-lock-rfid-keypad/) |
| Smart Energy Meter with Real-Time Bill & Overload Alert | ESP32 | PZEM-004T v3.0, 100A Split-Core CT Clamp, 0.96" OLED | Intermediate | [Project Page](https://aveshtech.in/projects/smart-energy-meter-bill-overload-alert/) |
| Smart Indoor Air Quality Monitor (CO2, VOC, PM2.5) | ESP32 | Plantower PMS5003 Laser PM2.5, MQ-135, BME280, OLED | Intermediate | [Project Page](https://aveshtech.in/projects/smart-indoor-air-quality-monitor-co2-voc-pm25/) |
| IoT Smart Water Tank Level Monitor & Auto Pump Controller | ESP8266 | JSN-SR04T Waterproof Ultrasonic, 30A 1HP Relay, Dry-Run Probe | Beginner | [Project Page](https://aveshtech.in/projects/iot-smart-water-tank-level-pump-controller/) |
| IoT LPG Gas Leak Detector with Auto Exhaust Fan | ESP8266 | MQ-6 LPG Sensor, Dual 10A Opto-Relay, 95dB Siren | Beginner | [Project Page](https://aveshtech.in/projects/iot-lpg-gas-leak-detector-exhaust-fan/) |
| Automated Curtain & Blind Opener with Light Sensor | ESP8266 | NEMA 17 Stepper, A4988/TMC2208, BH1750/LDR, Limit Switches | Intermediate | [Project Page](https://aveshtech.in/projects/automated-curtain-blind-opener-ldr/) |
| Smart Motion-Activated Staircase LED Controller | Arduino Nano | 2x HC-SR501 PIR, 5m WS2812B Strip, Ambient LDR | Beginner | [Project Page](https://aveshtech.in/projects/smart-motion-activated-staircase-led-controller/) |
| IoT Smart Mirror with Weather, News & Calendar | Raspberry Pi 4 | 7"/10" IPS Panel, Two-Way Acrylic Mirror, RCWL-0516 Radar | Advanced | [Project Page](https://aveshtech.in/projects/iot-smart-mirror-weather-news-calendar/) |

---

## 2. Smart Agriculture & Environment

| Project | MCU | Key Hardware / Sensors | Difficulty | Build Details |
| :--- | :--- | :--- | :--- | :--- |
| IoT Automated Drip Irrigation with Weather Forecast | ESP32 | 2x Capacitive Soil Probes, 12V Brass Solenoid Valve, YF-S201 | Intermediate | [Project Page](https://aveshtech.in/projects/iot-automated-drip-irrigation-weather-forecast/) |
| IoT Soil NPK, pH & EC Monitoring Station | ESP32 | RS485 7-in-1 Industrial Soil Probe, MAX485, 1.3" OLED | Advanced | [Project Page](https://aveshtech.in/projects/iot-soil-npk-ph-ec-monitoring-station/) |
| Solar-Powered LoRaWAN Weather Station for Farms | ESP32 + LoRa | 2x SX1278 LoRa, BME280, Optical Rain Sensor, Solar MPPT | Advanced | [Project Page](https://aveshtech.in/projects/solar-powered-lorawan-weather-station-farms/) |
| Smart Hydroponics Nutrient & pH Automation System | ESP32 | ADS1115 16-bit ADC, BNC pH Electrode, TDS, 2x Peristaltic Pumps | Advanced | [Project Page](https://aveshtech.in/projects/smart-hydroponics-nutrient-ph-automation/) |
| Smart Greenhouse Climate & Humidity (VPD) Controller | ESP32 | SHT31/DHT22, 4-Ch Relay, Ultrasonic Mister, Exhaust Fan | Intermediate | [Project Page](https://aveshtech.in/projects/smart-greenhouse-climate-humidity-controller/) |
| Leaf Wetness & Orchard Disease Prediction Node | ESP32 | Dielectric Leaf Wetness Plate, DHT22, Solar Pack | Intermediate | [Project Page](https://aveshtech.in/projects/leaf-wetness-orchard-disease-prediction-node/) |
| LoRa-Based Forest Fire Early Detection Node | ESP32 + LoRa | 2x SX1278 LoRa, Dual IR Flame, MQ-2 Smoke, BME280 | Advanced | [Project Page](https://aveshtech.in/projects/lora-forest-fire-early-detection-node/) |

---

## 3. Healthcare, Wearables & Assistive Tech

| Project | MCU | Key Hardware / Sensors | Difficulty | Build Details |
| :--- | :--- | :--- | :--- | :--- |
| IoT Remote Patient Heart Rate & SpO2 Monitor | ESP32 | MAX30102 Optical PPG Sensor, 0.96" OLED, Finger Clip | Intermediate | [Project Page](https://aveshtech.in/projects/iot-remote-patient-heart-rate-spo2-monitor/) |
| Wireless ECG Monitoring System with Cloud Dashboard | ESP32 | AD8232 Single-Lead ECG Front-End, Ag/AgCl Pads, Isolated LiPo | Advanced | [Project Page](https://aveshtech.in/projects/wireless-ecg-monitoring-system-cloud-dashboard/) |
| Smart Fall Detection Wearable for Elderly with SOS | ESP32 | MPU6050 6-Axis IMU, NEO-6M GPS, SOS Cancel Buzzer | Intermediate | [Project Page](https://aveshtech.in/projects/smart-fall-detection-wearable-elderly-sos/) |
| Smart Blind Stick with Obstacle, Water & GPS SOS | Arduino Nano | 2x HC-SR04 Ultrasonic, Water Probe, Haptic Motor, NEO-6M GPS | Intermediate | [Project Page](https://aveshtech.in/projects/smart-blind-stick-ultrasonic-water-gps/) |
| Sign Language to Speech & Text Smart Glove | ESP32 | 5x Flex Bend Sensors, MPU6050 IMU, DFPlayer Mini Audio | Advanced | [Project Page](https://aveshtech.in/projects/sign-language-speech-text-smart-glove/) |
| IoT IV Drip Fluid Level & Flow Rate Monitor | ESP8266 | 1kg Load Cell + HX711, IR Drip-Chamber Counter, OLED | Intermediate | [Project Page](https://aveshtech.in/projects/iot-iv-drip-fluid-level-flow-rate-monitor/) |

---

## 4. Safety, Security & Surveillance

| Project | MCU | Key Hardware / Sensors | Difficulty | Build Details |
| :--- | :--- | :--- | :--- | :--- |
| ESP32-CAM Wi-Fi Security Camera with Telegram Alerts | ESP32-CAM | OV2640 2MP, AM312/HC-SR501 PIR, External IPEX Antenna | Intermediate | [Project Page](https://aveshtech.in/projects/esp32-cam-wifi-security-camera-telegram-alerts/) |
| IoT Biometric Fingerprint Attendance & Access System | ESP32 | R307 Optical Fingerprint Scanner, 0.96" OLED, Sheets Sync | Intermediate | [Project Page](https://aveshtech.in/projects/iot-biometric-fingerprint-attendance-access/) |
| Smart Anti-Theft Bike & Vehicle GPS Immobilizer | ESP32 | NEO-6M GPS, SIM800L GSM, MPU6050, 30A Ignition Relay | Advanced | [Project Page](https://aveshtech.in/projects/smart-anti-theft-bike-vehicle-gps-immobilizer/) |
| Smart Helmet with Accident Detection & Alcohol Interlock | Arduino Nano | 2x NRF24L01, MQ-3 Alcohol, FSR Wear Strip, MPU6050, SIM800L | Intermediate | [Project Page](https://aveshtech.in/projects/smart-helmet-accident-detection-alcohol-interlock/) |
| Smart Coal Mine & Confined Space Toxic Gas Monitor | ESP32 + LoRa | MQ-7 (CO), MQ-4 (CH4), MQ-135, 2x SX1278 LoRa, OLED | Advanced | [Project Page](https://aveshtech.in/projects/smart-coal-mine-confined-space-gas-monitor/) |
| Smart Drowsiness & Alcohol Detection Driver Dashboard | Raspberry Pi 4 | Pi Camera + 850nm IR LED, MQ-3 Alcohol, OpenCV/MediaPipe | Advanced | [Project Page](https://aveshtech.in/projects/smart-drowsiness-alcohol-detection-driver-dashboard/) |

---

## 5. Industrial IoT (IIoT) & Smart Energy / EV

| Project | MCU | Key Hardware / Sensors | Difficulty | Build Details |
| :--- | :--- | :--- | :--- | :--- |
| IoT Predictive Maintenance Vibration Monitor (FFT) | ESP32 | ADXL345/MPU6050 SPI Accelerometer, DS18B20 Bearing Temp | Advanced | [Project Page](https://aveshtech.in/projects/iot-predictive-maintenance-vibration-monitor-motors/) |
| Modbus RTU RS485 to MQTT Industrial Gateway | ESP32 | Isolated MAX485, UART2 Bridge, DIN-Rail Enclosure | Advanced | [Project Page](https://aveshtech.in/projects/modbus-rtu-rs485-mqtt-industrial-gateway/) |
| Automated 3-Phase Motor Protection & Starter | ESP32 | 3x ZMPT101B Voltage, ACS712/SCT-013 Current, Contactor Relay | Advanced | [Project Page](https://aveshtech.in/projects/automated-3-phase-motor-protection-starter/) |
| Automated Dip Coating / Lab Process Stepper Rig | Arduino Uno | CNC Shield V3, A4988, NEMA 17, T8 Leadscrew, Limit Stops | Intermediate | [Project Page](https://aveshtech.in/projects/automated-dip-coating-lab-process-stepper/) |
| Smart EV Battery Management & Cell Monitoring (BMS) | ESP32 | 3S 18650 Bank, INA219, Precision Dividers, NTC Thermistors | Advanced | [Project Page](https://aveshtech.in/projects/smart-ev-battery-management-bms-node/) |
| IoT Smart EV Charging Station with RFID Billing | ESP32 | MFRC522 RFID, PZEM-004T v3.0, 30A Relay, 16x2 I2C LCD | Intermediate | [Project Page](https://aveshtech.in/projects/iot-smart-ev-charging-station-rfid-billing/) |
| IoT Power Factor & Auto Capacitor Bank Corrector (APFC) | Arduino / ESP32 | Dual Zero-Crossing Detectors, Stepped AC Capacitor Bank | Advanced | [Project Page](https://aveshtech.in/projects/iot-power-factor-auto-capacitor-bank-corrector/) |

---

## 6. Smart City, Robotics & Edge Vision (AIoT)

| Project | MCU | Key Hardware / Sensors | Difficulty | Build Details |
| :--- | :--- | :--- | :--- | :--- |
| Arduino 5-Finger Bionic Robotic Hand Kit | Arduino Uno R3 | 5x MG90S Metal Servos, Sensor Shield V5, Dyneema Tendons, 5V 3A PSU | Intermediate | [Kit Page](https://aveshtech.in/products/arduino-bionic-hand-robotics-kit/) · [Starter Repo](https://github.com/AveshTechnologies/arduino-5-finger-bionic-hand-robotics-kit) |
| Raspberry Pi License Plate Recognition (ANPR) Smart Gate | Raspberry Pi 4 | Pi Camera, OpenCV + Tesseract OCR, Ultrasonic, SG90 Gate | Advanced | [Project Page](https://aveshtech.in/projects/raspberry-pi-license-plate-recognition-anpr-gate/) |
| Edge AI Face Recognition Attendance System | Raspberry Pi 4 | Pi Camera / UVC Cam, 128-D Face Encoding + Blink Liveness | Advanced | [Project Page](https://aveshtech.in/projects/edge-ai-face-recognition-attendance-system/) |
| AIoT Plant Leaf Disease & Chlorophyll Scanner | Raspberry Pi 4 | Pi Camera Macro Hood, MobileNetV2 TFLite, TCS3200 | Advanced | [Project Page](https://aveshtech.in/projects/aiot-plant-leaf-disease-chlorophyll-scanner/) |
| Edge AI Helmet & PPE Safety Compliance Camera | Raspberry Pi 4/5 | Pi Camera, Quantized ONNX YOLOv8n, Turnstile Relay | Advanced | [Project Page](https://aveshtech.in/projects/edge-ai-helmet-ppe-safety-compliance-camera/) |
| Smart Gesture-Controlled 4-DOF Robotic Arm (ESP-NOW) | 2x ESP32 | MPU6050 Glove TX, PCA9685 16-Ch PWM, 4x Metal Servos | Intermediate | [Project Page](https://aveshtech.in/projects/smart-gesture-controlled-robotic-arm-wifi/) |
| IoT Density-Based Smart Traffic Light + Ambulance Priority | Arduino Mega | 8x IR Lane Queue Sensors, 4x RYG Poles, RF Ambulance TX | Intermediate | [Project Page](https://aveshtech.in/projects/iot-density-based-smart-traffic-light-ambulance/) |
| AIoT Smart Waste Segregation Bin (Metal, Wet, Dry) | Arduino / ESP32 | LJ12A3 Inductive Metal Sensor, Moisture Plate, Carousel Servos | Intermediate | [Project Page](https://aveshtech.in/projects/aiot-smart-waste-segregation-bin-metal-wet-dry/) |

---

## Engineering Guides & Open Resources

- [Best B.Tech Final Year ESP32 & IoT Projects (India)](https://aveshtech.in/guides/best-btech-final-year-esp32-iot-projects-india/)
- [ESP32 vs Arduino vs Raspberry Pi for College Projects](https://aveshtech.in/guides/esp32-vs-arduino-vs-raspberry-pi-college-projects/)
- [Best DIY Robotics & Drone Kits in India](https://aveshtech.in/guides/best-diy-robotics-drone-kits-india/)
- [Custom 3D Printing Cost Guide India](https://aveshtech.in/guides/custom-3d-printing-cost-guide-india/)
- [How 3D Shadow Projection Lamps Work](https://aveshtech.in/guides/how-3d-shadow-projection-lamps-work/)

---

## About Avesh Technologies

Built and bench-tested at **Avesh Technologies** (Mohali / Chandigarh, India) — maker workshop & engineering lab crafting 3D shadow projection lamps, custom 3D printed enclosures & decor, and 192 ESP32, Arduino, ESP8266 & Raspberry Pi IoT hardware kits.

- **Official Store:** https://aveshtech.in
- **Top 20 Flagship 3D-Enclosed IoT Kits:** https://aveshtech.in/top-20-iot-kits/
- **192 IoT & Robotics Projects Hub:** https://aveshtech.in/projects/
- **Custom 3D Printing Quote Engine:** https://aveshtech.in/custom-3d-printing
- **YouTube Demos & Bench Tests:** https://www.youtube.com/@AveshTechnologies
- **LinkedIn:** https://www.linkedin.com/company/aveshtech-in/
- **Instagram:** https://www.instagram.com/aveshtech.in_/
- **Engineering Support:** support@aveshtech.in | WhatsApp: https://wa.me/917988456595
