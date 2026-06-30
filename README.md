Gateway Industrial EtherNet/IP → MQTT → Dashboard en la Nube


Estado del proyecto: 🟡 En desarrollo — fase de diseño de arquitectura completada, implementación en curso.
Este repositorio documenta el proceso completo de construcción, desde el diseño hasta los resultados, a medida que avanza.



El problema

Una gran cantidad de plantas industriales operan con PLCs Allen-Bradley (Rockwell Automation) que se comunican mediante EtherNet/IP, un protocolo robusto pero cerrado al ecosistema de Rockwell. Estos PLCs suelen estar aislados de cualquier sistema de monitoreo remoto o plataforma en la nube, ya sea por costo de licencias SCADA, por antigüedad del equipo, o porque integrarlos a IoT requiere hardware industrial costoso.

Este proyecto resuelve ese problema con un enfoque de bajo costo: un microcontrolador ESP32-S3 actúa como gateway, leyendo datos directamente del PLC vía EtherNet/IP y publicándolos a un broker MQTT, desde donde son visualizados en un dashboard en tiempo real. El objetivo es demostrar que es posible llevar datos de planta a la nube sin reemplazar la infraestructura de automatización existente.

Arquitectura

┌─────────────────────────┐
│  PLC Allen-Bradley       │   (simulado en VMware con software
│  (CompactLogix / similar)│    de Rockwell — Studio 5000 / RSLogix)
└───────────┬──────────────┘
            │ EtherNet/IP (Ethernet)
            ▼
┌─────────────────────────┐
│  ESP32-S3 (gateway)      │   Lee tags del PLC vía EtherNet/IP
│  + módulo Ethernet       │   Empaqueta los datos
└───────────┬──────────────┘
            │ WiFi → MQTT (TLS)
            ▼
┌─────────────────────────┐
│  Broker MQTT (Mosquitto) │
└───────────┬──────────────┘
            │
            ▼
┌─────────────────────────┐
│  Node-RED                │   Procesa, transforma, enruta
└───────────┬──────────────┘
            │
            ▼
┌─────────────────────────┐
│  Grafana / InfluxDB      │   Dashboard en tiempo real
└─────────────────────────┘

Decisiones de diseño

¿Por qué EtherNet/IP en lugar de Modbus?
Modbus es el protocolo más común en proyectos de portafolio de IoT industrial porque es simple y bien documentado. Sin embargo, no es el protocolo nativo de los PLCs Allen-Bradley — para usarlo se necesitaría un módulo de comunicación adicional que traduzca. EtherNet/IP es el protocolo real que hablan estos PLCs de fábrica, por lo que implementarlo directamente refleja con mayor fidelidad un escenario real de planta y es una habilidad menos común entre proyectos de hobby con ESP32.

¿Por qué ESP32-S3 y no un PLC/gateway industrial comercial?
El objetivo es demostrar que es posible construir una solución de bajo costo y igualmente confiable para casos de uso donde no se justifica la inversión en un gateway industrial certificado (ej. plantas pequeñas, pilotos, monitoreo no crítico).

¿Por qué MQTT con TLS hacia la nube?
MQTT es el estándar de facto en IoT por su bajo consumo de ancho de banda y modelo publicador/suscriptor, ideal para telemetría continua. TLS asegura que los datos de planta no viajen en texto plano por la red.

Estado actual y hoja de ruta


 Definición de arquitectura y protocolo de comunicación
 Configuración del entorno de simulación (PLC virtual Allen-Bradley en VMware)
 Implementación de cliente EtherNet/IP en ESP32-S3
 Prueba de lectura de tags entre ESP32 y PLC virtual
 Publicación de datos a broker MQTT (Mosquitto)
 Flujo de procesamiento en Node-RED
 Dashboard en Grafana con datos históricos (InfluxDB)
 Documentación de despliegue con Docker Compose
 Pruebas con hardware real (PLC físico, si está disponible)


Stack técnico

ComponenteTecnología MicrocontroladorESP32-S3
Protocolo PLC  EtherNet/IP
Entorno de simulación PLCV  Mware Workstation + Studio 5000 / RSLogix (Allen-Bradley)
Mensajería  MQTT (Mosquitto)
Procesamiento de flujo   Node-RED
Almacenamiento histórico  InfluxDB
Visualización  GrafanaFirmwareC++ / PlatformIO

Sobre este proyecto

Este repositorio forma parte de un portafolio técnico orientado a demostrar experiencia práctica en integración OT/IT (Operational Technology / Information Technology) — el puente entre sistemas de automatización industrial tradicionales y plataformas modernas de IoT y nube.

Construido por Nerley Adrián Giraldo Gómez, Ingeniero de Electrónica con más de 25 años de experiencia en automatización industrial (PLC, SCADA, HMI) y 20 años de práctica independiente en sistemas embebidos e IoT.
