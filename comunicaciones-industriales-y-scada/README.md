# Comunicaciones Industriales y SCADA (2027339)

[← Inicio del repositorio](../README.md)

**Programa de Ingeniería Mecatrónica · Libre elección · 3 créditos**<br>
Profesor: Eduardo Barrera Gualdrón · 16 semanas, 4 horas semanales

| Día | Horario | Lugar |
| --- | --- | --- |
| Martes | 9–11 h | 411-101 Laboratorio de Automatización de Máquinas (LabAuto) |
| Jueves | 9–11 h | 408-102 LABSIR |

> [!NOTE]
> Contenido tomado del plan de estudios del curso (versión 2, planeación 2027-1S). La distribución por semanas es orientativa y puede ajustarse al calendario, a la disponibilidad de los laboratorios y al avance del grupo.

## De qué se trata el curso

Una planta automatizada no es un PLC aislado: es un controlador que habla con robots, interfaces de operación, bases de datos y servicios en la nube. Este curso recorre esa integración paso a paso: empieza con el control discreto en un PLC Allen-Bradley, incorpora un robot ABB y un SCADA en Node-RED y termina con comunicaciones industriales, IIoT y aplicaciones inteligentes. Se trabaja en simulación y con equipos físicos, con énfasis en arquitectura, interoperabilidad, diagnóstico, seguridad y evidencia técnica.

```mermaid
flowchart TB
    subgraph IT["IT · nube y servicios"]
        BOT["Telegram Bot<br/>asistentes de voz"]
        BRK["Broker MQTT"]
    end
    subgraph SUP["Nivel 2 · Supervisión"]
        NR["Node-RED<br/>Dashboard SCADA<br/>alarmas e históricos"]
        VIS["Visión artificial<br/>Python"]
    end
    subgraph CTRL["Nivel 1 · Control"]
        PLC["PLC Allen-Bradley<br/>Studio 5000"]
        ROB["Robot ABB<br/>RobotStudio"]
    end
    subgraph CAMPO["Nivel 0 · Proceso"]
        FIO["Factory I/O<br/>escena virtual"]
        CEL["Celda física<br/>sensores y actuadores"]
    end
    FIO <-- "OPC DA" --> PLC
    CEL --- PLC
    PLC <-- "señales de coordinación" --> ROB
    ROB <-- "OPC UA / IoT Gateway" --> NR
    PLC <-- "OPC / Modbus" --> NR
    NR <-- "MQTT" --> BRK
    NR --> BOT
    VIS --> NR
```

<p align="center"><sub>Arquitectura de referencia del curso. Las tecnologías de cada enlace se estudian en el módulo indicado.</sub></p>

**Objetivo general:** diseñar e implementar una solución de automatización industrial integrada que articule controladores PLC, robots industriales, sistemas SCADA y tecnologías de comunicación e IIoT, mediante prácticas experimentales, análisis de datos y validación funcional en entornos simulados y físicos.

## Módulos y resultados de aprendizaje

| Carpeta | Módulo | Semanas | Tecnologías | Resultado de aprendizaje | Evidencia |
| --- | --- | --- | --- | --- | --- |
| [Módulo I](modulo-1-plc-y-control-discreto/README.md) | PLC y control discreto · *Controlar* | 1–5 | Allen-Bradley, Studio 5000, RSLinx, Factory I/O, OPC DA | **RA1 · Control:** analizar, representar con GRAFCET y programar en Ladder un proceso discreto, verificándolo con PLC y Factory I/O | Reto 1 (20 %) |
| [Módulo II](modulo-2-robot-abb-y-scada/README.md) | Robots ABB, integración PLC–robot y SCADA · *Integrar y supervisar* | 6–11 | RobotStudio, robot ABB físico, IoT Gateway, OPC UA, Node-RED | **RA2 · Integración robótica:** secuencia coordinada PLC–robot ABB físico con órdenes, estados y confirmaciones.<br>**RA3 · Supervisión SCADA:** Dashboard en Node-RED para supervisar y operar, con históricos y alarmas | Reto 2 (30 %) |
| [Módulo III](modulo-3-comunicaciones-e-iiot/README.md) | Comunicaciones industriales, IIoT y aplicaciones inteligentes · *Comunicar e innovar* | 12–14 | Node-RED, Modbus, MQTT, Telegram Bot, asistentes de voz, visión artificial con Python | **RA4 · Comunicaciones:** configurar y diagnosticar enlaces OPC DA, OPC UA, Modbus y MQTT.<br>**RA5 · IIoT e innovación:** integrar una aplicación IIoT, de visión o de asistencia digital | Prácticas que se incorporan al proyecto |
| [Proyecto final](proyecto-final/README.md) | Proyecto integrador · *Aplicar y demostrar* | 15–16 | Base PLC–robot–SCADA + componente IIoT o inteligente | RA1 a RA5 | Proyecto final (50 %) |

```mermaid
flowchart LR
    M1["Módulo I<br/>PLC y control discreto<br/>Reto 1"] --> M2["Módulo II<br/>Robot ABB + SCADA<br/>Reto 2"] --> M3["Módulo III<br/>Comunicaciones e IIoT"] --> PF(["Proyecto final<br/>integrador"])
```

## Evaluación

| Componente | Porcentaje | Evidencia principal |
| --- | --- | --- |
| Reto 1 · PLC y control discreto | 20 % | Factory I/O, Ladder, GRAFCET y video |
| Reto 2 · PLC, robot ABB físico y SCADA | 30 % | Integración física, Dashboard, alarmas, históricos y video |
| Proyecto final integrador | 50 % | Solución funcional, componente IIoT o inteligente, pruebas y sustentación |

Cada entrega incluye arquitectura de comunicaciones, justificación técnica, evidencia funcional y una reflexión sobre las dificultades encontradas. La metodología es aprendizaje basado en retos, con demostraciones guiadas, trabajo colaborativo y pruebas de laboratorio.

> [!WARNING]
> El uso de robots físicos requiere supervisión y cumplir las normas de seguridad del LABSIR. La demostración física es obligatoria en el Reto 2; los turnos de acceso se programan con el docente.

## Recursos

- Laboratorio de Automatización de Máquinas: PLC Allen-Bradley, estaciones de trabajo y red de comunicaciones. Es la misma plataforma de las [guías de PAC y servomecanismos](../servomecanismos/guias-pac-y-servomecanismos/README.md); la [guía 0](../servomecanismos/guias-pac-y-servomecanismos/guia-0-arquitectura-y-laboratorio/README.md) describe la red del laboratorio y la [guía 1](../servomecanismos/guias-pac-y-servomecanismos/guia-1-proyecto-y-modulos-io/README.md), cómo crear un proyecto en Studio 5000.
- LABSIR: RobotStudio y robots ABB, con programación de turnos y protocolos de seguridad.
- Software: Studio 5000, RSLinx, Factory I/O, RobotStudio, Node-RED, Python y las herramientas de comunicación de cada práctica.
- Computador con Windows con capacidad para simulación y acceso a las licencias institucionales disponibles.
- Los servicios externos (bots, asistentes, brokers) se usan solo cuando estén habilitados y sean adecuados para el entorno académico.

## Alineación con ABET (orientativa)

| Resultado | Contribución | Evidencias |
| --- | --- | --- |
| SO1 · Resolución de problemas | Alta | GRAFCET, Ladder, diagnóstico de integración |
| SO2 · Diseño de ingeniería | Alta | Arquitectura y solución integrada bajo restricciones |
| SO3 · Comunicación | Media | Video técnico, diagramas y sustentación |
| SO5 · Trabajo en equipo | Media | Roles y pruebas colaborativas |
| SO6 · Experimentación | Media | Pruebas, históricos, mediciones y conclusiones |
| SO7 · Aprendizaje continuo | Alta | Exploración de protocolos, IIoT y tecnologías emergentes |

## Bibliografía y recursos de consulta

- Petruzella, F. D. *Programmable Logic Controllers*, 6.ª ed. McGraw-Hill, 2022.
- Rodríguez Penin, A. *Sistemas SCADA*, 3.ª ed. Alfaomega, 2013.
- International Society of Automation. *ANSI/ISA-95, Enterprise-Control System Integration*.
- OpenJS Foundation. [Node-RED User Guide](https://nodered.org/docs/user-guide/).
- OPC Foundation. [Documentación de OPC UA](https://opcfoundation.org/).
- Modbus Organization. [MODBUS Application Protocol Specification](https://www.modbus.org/).
- OASIS. [MQTT Version 5.0](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html).
- ABB Robotics. Documentación técnica de RobotStudio y del controlador ABB correspondiente.
- Rockwell Automation. Documentación de Studio 5000, RSLinx y controladores Allen-Bradley.

## Estado del material

> [!NOTE]
> Esta carpeta tiene por ahora la estructura del curso y el contenido de cada módulo según el plan de estudios. Las guías de práctica se irán agregando en la carpeta de cada módulo.
