# SATLINK-ORBITIUM_2026


# 🛰️ SATLINK · ORBITIUM — Proyecto de Telemetría Estratosférica (Edición 2026)

Sistema integral de adquisición, transmisión de largo alcance, procesamiento y visualización en tiempo real para misión estratosférica (~15 km de altitud), desarrollado por el Equipo IT9 de la carrera de Ingeniería en Tecnologías de la Información y Comunicaciones (TICs)** del Instituto Tecnológico de Pabellón de Arteaga (ITPA / TecNM).

---

##  Equipo de Desarrollo (IT9)


## Visión General y Arquitectura del Sistema

El objetivo de ORBITIUM es mantener un flujo confiable y continuo de telemetría desde la cápsula en ascenso hasta la estación terrena, operando bajo restricciones de radiofrecuencia y condiciones ambientales extremas.

[Sensores: BME280 + GPS] 
       │
       ▼
[Nodo: Heltec ESP32 LoRa V3] ──(Empaquetado Binario: 11 Bytes)──► [LoRaWAN US915 · Sub-banda 2]
                                                                             │
                                                                             ▼
[Dashboard: ORBITIUM (React/TS)] ◄──(WebSockets)── [FastAPI + PostgreSQL] ◄──(MQTT)── [Gateway + ChirpStack]

Componentes principales del flujo:

Sensores a bordo: Sensor ambiental BME280 (temperatura, humedad, presión) y receptor GPS (TinyGPS++) para geoposicionamiento y altitud.

Nodo de vuelo: Placa Heltec ESP32 LoRa V3 encargada de la lectura, lógica de seguridad y empaquetado binario.

Enlace de radio: Protocolo LoRaWAN en la banda US915 (Sub-banda 2, canales 8–15) conectado a la infraestructura del ITPA.

Red de servidores: Gestión de dispositivos y sesiones OTAA mediante ChirpStack.

Estación terrena (Backend): Ingesta asíncrona vía MQTT, validación de esquemas con FastAPI (Pydantic) y almacenamiento persistente en PostgreSQL (con metadatos de radio como RSSI, SNR, Gateway ID y marcas de tiempo UTC).

Interfaz de operación (Frontend): Tablero en tiempo real ORBITIUM desarrollado en React + TypeScript.

Firmware e Integración de Hardware

Durante las pruebas de integración se resolvieron conflictos críticos de comunicación entre periféricos:

Aislamiento de buses: Se separó el bus I²C del sensor BME280 mediante una instancia dedicada (TwoWire BusBME = TwoWire(0)) y se reservó HardwareSerial(2) exclusivamente para las tramas NMEA del GPS.

Estabilidad sobre complejidad: Se retiró el módulo MPU6050 de la integración final para eliminar bloqueos de bus (Lat/Lon/Alt = 0) y garantizar la máxima estabilidad de las mediciones obligatorias de la misión.

Autenticación OTAA: Sincronización estricta de credenciales (AppKey, DevEUI, JoinEUI en config_lorawan.h) y rutinas de limpieza de Nonces en memoria no volátil para asegurar un ciclo limpio JoinRequest ➔ JoinAccept y uplinks estables en el FPort 17.

Ingeniería de Datos: Payload Binario de 11 Bytes

Para respetar las restricciones de ancho de banda y tamaño de paquete en Data Rate bajos (DR0), se sustituyó el formato JSON por una trama binaria compacta de 11 bytes con escalado de enteros:


![alt text](image.png)

Estación Terrena y Dashboard (ORBITIUM)

Persistencia de estado en UI: Dado que algunos paquetes llegan alternados por tipo de sensor, la interfaz en React conserva la última lectura válida de cada métrica evitando parpadeos, mostrando además la antigüedad del dato (Data Age) y el estado de conexión del WebSocket.

Predicción de trayectoria (Tawhiri): Integración con el motor de predicción meteorológica Tawhiri utilizando la última posición GPS válida y perfiles de ascenso/descenso para estimar la ruta, el punto de impacto y el tiempo estimado de llegada (ETA), facilitando la recuperación física en campo.

Consola de comandos y bitácora: Envío de comandos downlink (MARCO / CORTE / baliza) con registro de latencia (RTT), RSSI y SNR.

Seguridad, Estructura y Recuperación

Lógica de Corte Térmico (Separación del Globo)
Sistema libre de pirotecnia activado mediante un interruptor de estado sólido (MOSFET) con tiempo calibrado de 2.6 s sobre hilo térmico:

Monitoreo barométrico con BME280.

Ventana de validación sostenida de 10 segundos.

Confirmación de altitud mediante GPS (umbral objetivo: 15 km / watchdog de tiempo).

Ejecución de corte y despliegue del paracaídas.

Diseño Estructural y Térmico

Cuerpo de la cápsula: Construida en Poliestireno Extruido (XPS) con paredes de 2.5 cm de grosor para aislamiento térmico extremo.

Sellado: Junta estructural hermética con Silicona RTV de alta temperatura (segura para sensores).

Dimensiones y masa: 20 cm de alto × 15 cm de ancho/diámetro, con una masa total estructural verificada de 616.1 g (dentro del límite reglamentario de ≤ 750 g para el tren de vuelo).

Sistema de deceleración: Paracaídas propio con diseño geométrico paracónico fabricado en Nylon Ripstop ultraligero para maximizar el coeficiente de arrastre y estabilizar la orientación vertical durante el descenso.