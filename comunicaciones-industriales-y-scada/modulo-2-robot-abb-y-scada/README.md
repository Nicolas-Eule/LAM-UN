# Módulo II · Robots ABB, integración PLC–robot y SCADA: *Integrar y supervisar*

[← Módulo I](../modulo-1-plc-y-control-discreto/README.md) · [Comunicaciones Industriales y SCADA](../README.md) · Siguiente: [Módulo III →](../modulo-3-comunicaciones-e-iiot/README.md)

**Semanas 6–11 · LABSIR (408-102) y Laboratorio de Automatización de Máquinas (411-101)**<br>
Tecnologías: ABB RobotStudio, robot ABB físico, IoT Gateway, OPC UA, Node-RED

**Resultados de aprendizaje**

- **RA2 · Integración robótica:** implementar y demostrar una secuencia coordinada entre el PLC y un robot ABB físico, con intercambio de órdenes, estados y confirmaciones.
- **RA3 · Supervisión SCADA:** desarrollar un Dashboard en Node-RED que permita supervisar y operar variables del PLC y del robot, registrar históricos y gestionar alarmas.

## Para qué te sirve

En una celda real el robot no decide solo: el PLC de la línea le dice cuándo trabajar y el robot le confirma cuándo terminó. Ese intercambio de señales (*handshake*) es lo que más tiempo toma en una puesta en marcha y lo que más fallas produce. El SCADA es la ventana del operador y del ingeniero de mantenimiento a todo eso: estados, alarmas e históricos para saber qué pasó y cuándo.

## Contenidos

- Introducción a **RobotStudio**: programación de movimientos y rutinas con dos trayectorias; simulación y transferencia al robot físico.
- Integración **Node-RED – RobotStudio/ABB** mediante **OPC UA** e **IoT Gateway**; mecanismos de comunicación y diagnóstico.
- Coordinación de secuencias PLC–robot con las señales `ROBOT_READY`, `ROBOT_START`, `ROBOT_BUSY` y `ROBOT_DONE`: conteo de cinco cajas, solicitud, ejecución, confirmación y reinicio.
- **Dashboard SCADA**: supervisión, operación START/STOP, estados, alarmas, históricos y registro de variables.
- Buenas prácticas de seguridad en pruebas físicas.

## El handshake PLC–robot

El patrón general de una solicitud con confirmación es este (la secuencia exacta de la práctica la entrega el docente):

```mermaid
sequenceDiagram
    participant PLC
    participant R as Robot ABB
    R->>PLC: ROBOT_READY = 1 (en reposo, sin fallas)
    Note over PLC: condición de proceso cumplida<br/>(p. ej. cinco cajas contadas)
    PLC->>R: ROBOT_START = 1
    R->>PLC: ROBOT_BUSY = 1, ROBOT_READY = 0
    PLC->>R: ROBOT_START = 0 (la orden ya fue aceptada)
    Note over R: ejecuta la rutina
    R->>PLC: ROBOT_DONE = 1, ROBOT_BUSY = 0
    Note over PLC: registra el fin del ciclo<br/>y reinicia el conteo
    R->>PLC: ROBOT_DONE = 0, ROBOT_READY = 1
```

Puntos de diseño que conviene discutir:

- **Por qué bajar `ROBOT_START`** cuando el robot confirma con `BUSY`: si se deja en 1, el robot podría arrancar un segundo ciclo al terminar.
- **Tiempos máximos (*timeouts*)**: si `BUSY` no llega o `DONE` no llega a tiempo, el PLC debe generar una alarma en lugar de quedarse esperando.
- **Qué pasa si se cae la comunicación** a mitad del ciclo y cómo se recupera la secuencia.

### Arquitectura del Reto 2

```mermaid
flowchart LR
    PLC["PLC Allen-Bradley<br/>conteo y secuencia"] <-- "ROBOT_READY / START /<br/>BUSY / DONE" --> R["Robot ABB<br/>rutinas RAPID"]
    R <-- "OPC UA /<br/>IoT Gateway" --> NR["Node-RED<br/>Dashboard"]
    PLC <-- "OPC" --> NR
    NR --> OP(["Operador:<br/>START/STOP, estados,<br/>alarmas, históricos"])
```

> [!CAUTION]
> Las órdenes desde la interfaz (START/STOP en el Dashboard) **no reemplazan** las funciones de seguridad de la celda: paro de emergencia, protecciones y modos del robot. Todo trabajo con el robot físico se hace bajo supervisión y con las normas del LABSIR.

## Material de apoyo en este repositorio

| Tema | Dónde |
| --- | --- |
| Secuencias por pasos con bits de estado como transiciones | [Guía 6 de Servomecanismos](../../servomecanismos/guias-pac-y-servomecanismos/guia-6-secuencia-de-la-etiquetadora/README.md) |
| Paradas programadas frente a funciones de seguridad | [Guía 4 de Servomecanismos](../../servomecanismos/guias-pac-y-servomecanismos/guia-4-lenguajes-tags-y-estados-del-eje/README.md) |

## Evidencia · Reto 2 (30 %)

Integración física PLC–robot ABB–SCADA, Dashboard con alarmas e históricos, video y pruebas de operación coordinada. La demostración con el robot físico es obligatoria.

## Guías de práctica

> [!NOTE]
> Las guías de este módulo se publicarán en esta carpeta.
