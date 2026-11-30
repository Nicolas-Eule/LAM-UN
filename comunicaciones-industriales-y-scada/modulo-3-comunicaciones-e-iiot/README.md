# Módulo III · Comunicaciones industriales, IIoT y aplicaciones inteligentes: *Comunicar e innovar*

[← Módulo II](../modulo-2-robot-abb-y-scada/README.md) · [Comunicaciones Industriales y SCADA](../README.md) · Siguiente: [Proyecto final →](../proyecto-final/README.md)

**Semanas 12–14**<br>
Tecnologías previstas: Node-RED, Modbus, MQTT, Telegram Bot, asistentes de voz y visión artificial con Python. La selección final de actividades depende de la disponibilidad de equipos, servicios y tiempo.

**Resultados de aprendizaje**

- **RA4 · Comunicaciones:** configurar y diagnosticar enlaces industriales con OPC DA, OPC UA, Modbus y MQTT, explicando arquitectura, protocolos y flujos de datos.
- **RA5 · IIoT e innovación:** integrar una aplicación IIoT o de visión artificial o asistencia digital con el sistema automatizado, documentando pruebas, limitaciones y resultados.

## Para qué te sirve

Cuando una planta quiere "datos en la nube", mantenimiento predictivo o alertas al celular, el trabajo real es elegir el protocolo correcto para cada enlace, diagnosticar por qué no llegan los datos y hacerlo sin abrir la red de control a riesgos. Saber cuándo usar Modbus, OPC UA o MQTT, y por qué, es una de las competencias más pedidas en automatización hoy.

## Contenidos

- Arquitecturas **OT/IT e IIoT**: dispositivos, pasarelas, brokers, servicios y visualización.
- **Modbus**: modelo de datos, direccionamiento, funciones básicas y práctica de intercambio con Node-RED.
- **MQTT**: publicador, suscriptor, broker, *topics*, QoS y práctica de publicación y suscripción de variables.
- **Telegram Bot** para notificaciones, consulta de estados o interacción supervisada.
- Exploración de **asistentes de voz** para funciones no críticas.
- **Visión artificial** para verificar condiciones o detectar objetos o elementos de protección personal, con resultados integrados al Dashboard.
- **Ciberseguridad**: permisos, aislamiento OT/IT, manejo de credenciales y uso responsable de servicios externos.

## Los protocolos del curso, comparados

| Protocolo | Modelo | Qué transporta | Uso típico |
| --- | --- | --- | --- |
| **OPC DA** | Cliente–servidor sobre COM/DCOM de Windows | Valores, calidad y marca de tiempo de tags | Enlaces heredados en un mismo PC: RSLinx con Factory I/O o NX MCD |
| **OPC UA** | Cliente–servidor (y publicación–suscripción), multiplataforma, con seguridad integrada | Modelo de información con tipos, métodos y alarmas | Integración entre fabricantes y hacia sistemas superiores |
| **Modbus** (RTU / TCP) | Maestro–esclavo (cliente–servidor en TCP) | Registros y bobinas numerados, sin semántica | Medidores, variadores y equipos sencillos |
| **MQTT** | Publicación–suscripción a través de un broker | Mensajes en *topics*, con niveles de QoS | Telemetría IIoT hacia la nube o entre servicios |

```mermaid
flowchart LR
    subgraph PUB["Publicadores"]
        N1["Node-RED<br/>variables del PLC"]
        CAM["Visión artificial"]
    end
    B["Broker MQTT"]
    subgraph SUB["Suscriptores"]
        D["Dashboard"]
        T["Telegram Bot"]
        H["Histórico /<br/>base de datos"]
    end
    N1 -- "planta/celda1/estado" --> B
    CAM -- "planta/celda1/vision" --> B
    B --> D
    B --> T
    B --> H
```

<p align="center"><sub>En MQTT nadie se conecta directamente con nadie: todos hablan con el broker. Agregar un suscriptor nuevo no exige tocar a los publicadores.</sub></p>

> [!WARNING]
> Las funciones de voz, bots y servicios en la nube son para consulta y notificación, **no** para comandos críticos de la máquina. Nunca publiques credenciales en el código ni en el repositorio.

## Material de apoyo en este repositorio

| Tema | Dónde |
| --- | --- |
| OPC DA con RSLinx: *topics*, cliente de prueba y diagnóstico | [Instalación · OPC DA y NX MCD](../../servomecanismos/guias-pac-y-servomecanismos/00-instalacion-software/03-opc-da-y-nx-mcd.md) |
| Problemas frecuentes de comunicación OPC | [Instalación · problemas frecuentes](../../servomecanismos/guias-pac-y-servomecanismos/00-instalacion-software/04-problemas-frecuentes.md) |
| Red EtherNet/IP del laboratorio | [Guía 0 de Servomecanismos](../../servomecanismos/guias-pac-y-servomecanismos/guia-0-arquitectura-y-laboratorio/README.md) |

## Evidencia

Las prácticas de este módulo se incorporan al proyecto final.

## Guías de práctica

> [!NOTE]
> Las guías de este módulo se publicarán en esta carpeta.
