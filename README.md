# Gateway-Modbus-RTU-MQTT-Dashboard-Arquitectura

modbus-mqtt-gateway/
├── README.md                 ← lo más importante, ver abajo
├── firmware/                 ← código ESP32 (PlatformIO)
│   ├── src/main.cpp
│   ├── include/
│   └── platformio.ini
├── docs/
│   ├── arquitectura.png      ← diagrama del sistema
│   ├── capturas-grafana.png
│   └── plc-config.md         ← cómo configuraste el PLC virtual A-B
├── node-red/
│   └── flow-export.json      ← tu flujo exportado
└── docker-compose.yml        ← Mosquitto + Node-RED + Grafana listos para levantar
