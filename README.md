# LAM-UN · Laboratorio de Automatización de Máquinas

**Universidad Nacional de Colombia · Sede Bogotá**<br>
Facultad de Ingeniería · Departamento de Ingeniería Mecánica y Mecatrónica · Laboratorio 411-101

<p align="center">
  <img src=".github/assets/img/laboratorio-automatizacion-maquinas-411-101.jpg" alt="Laboratorio de Automatización de Máquinas 411-101: tableros PAC CompactLogix, tablero HMI, banco de control de motores y panel neumático SMC" width="100%">
</p>
<p align="center"><sub>Laboratorio 411-101: tableros de control con PAC (rotulados con su número y dirección IP), tablero HMI, banco de control de motores y panel de entrenamiento neumático.</sub></p>

---

## Bienvenida

Este repositorio reúne el material práctico del Laboratorio de Automatización de Máquinas: guías, archivos de trabajo, herramientas y criterios de entrega de los cursos que usan el laboratorio.

En el laboratorio se trabaja la automatización industrial de punta a punta: desde cablear un tablero que arranca un motor hasta programar un controlador que coordina varios servomotores, supervisarlo con un SCADA y validarlo contra su gemelo digital. La idea es que aprendas haciendo, con los mismos equipos y el mismo software que vas a encontrar en una planta.

## Qué puedes aprender y hacer en el laboratorio

```mermaid
flowchart TB
    N4["Nivel 4 · Gestión del negocio<br/>ERP, planeación"]
    N3["Nivel 3 · Gestión de operaciones<br/>MES, históricos, IIoT, nube"]
    N2["Nivel 2 · Supervisión<br/>SCADA, HMI, Node-RED, alarmas"]
    N1["Nivel 1 · Control<br/>PLC y PAC: Allen-Bradley, Siemens, Schneider Electric"]
    N0["Nivel 0 · Proceso<br/>Motores, servos, variadores, neumática, sensores"]
    N4 --- N3 --- N2 --- N1 --- N0
```

<p align="center"><sub>Niveles de un sistema de automatización según el modelo ISA-95. El laboratorio trabaja del nivel 0 al 3.</sub></p>

| Área | Qué haces | Equipos y software | Dónde se trabaja |
| --- | --- | --- | --- |
| [Tableros y control de motores](#1-tableros-eléctricos-y-control-de-motores) | Cablear circuitos de mando y potencia para motores monofásicos y trifásicos | Contactores, guardamotores, relés térmicos, variador de frecuencia, arrancador suave | Banco de control de motores |
| [Conexiones de potencia](#2-conexiones-de-potencia-para-motores) | Alimentar y proteger motores; conexión estrella y triángulo; puesta a tierra | Minibreakers, borneras, motor de inducción | Banco de control de motores |
| [Neumática y electroneumática](#3-neumática-y-electroneumática) | Diseñar y montar circuitos neumáticos y gobernarlos desde un PLC | Panel SMC: cilindros, electroválvulas, unidad de mantenimiento | Panel neumático |
| [PLC y PAC de varias marcas](#4-plc-y-pac-de-distintas-marcas) | Programar control discreto y secuencial en los lenguajes de la IEC 61131-3 | Allen-Bradley, Siemens, Schneider Electric | Tableros PAC |
| [Control de movimiento y servomecanismos](#5-control-de-movimiento-y-servomecanismos) | Configurar ejes, servodrives y perfiles de movimiento; sincronizar ejes | CompactLogix 1769-L30ERM, Kinetix 350, servomotores MPL, Studio 5000 | Tableros PAC y estación de servos |
| [Comunicaciones industriales y SCADA](#6-comunicaciones-industriales-y-scada) | Conectar controladores, robots e interfaces; supervisar, registrar y alarmar | EtherNet/IP, OPC DA, OPC UA, Modbus, MQTT, Node-RED, HMI PanelView | Red del laboratorio |
| [Gemelos digitales y puesta en marcha virtual](#7-gemelos-digitales-y-puesta-en-marcha-virtual) | Probar el programa del controlador contra un modelo virtual de la máquina | Siemens NX MCD, Logix Emulate, Factory I/O | Tu computador y el laboratorio |

### 1. Tableros eléctricos y control de motores

Un tablero de control de motores separa dos circuitos: el de **mando**, que decide cuándo arranca y para el motor, y el de **potencia**, que le entrega la energía. El banco del laboratorio tiene los elementos de un tablero industrial típico:

<p align="center">
  <img src=".github/assets/img/tablero-control-de-motores.jpg" alt="Banco de control de motores del laboratorio con sus componentes señalados: minibreakers bifásico y tripolar, fuente de alimentación, contactor, riel DIN, pilotos, pulsadores, pulsador de emergencia, selector, borneras, guardamotor, variador de frecuencia, arrancador suave, relé térmico y motor AC" width="90%">
</p>
<p align="center"><sub>Banco de control de motores del laboratorio y sus componentes.</sub></p>

| Componente | Circuito | Para qué sirve |
| --- | --- | --- |
| Minibreaker tripolar | Potencia | Protege la alimentación trifásica contra cortocircuito y sobrecorriente, y permite seccionarla |
| Minibreaker bifásico | Mando | Protege la alimentación del circuito de mando y de la fuente |
| Guardamotor | Potencia | Protección del motor en un solo equipo: magnética contra cortocircuito y térmica ajustable contra sobrecarga |
| Contactor | Potencia y mando | Interruptor electromecánico que conecta el motor cuando se energiza su bobina; sus contactos auxiliares sirven para enclavamientos |
| Relé térmico | Potencia y mando | Detecta la sobrecarga del motor y abre un contacto en el circuito de mando para desconectar el contactor |
| Arrancador suave | Potencia | Sube la tensión del motor de forma gradual para limitar la corriente y el golpe mecánico en el arranque |
| Variador de frecuencia | Potencia | Controla la velocidad del motor variando la frecuencia y la tensión; permite rampas e inversión de giro |
| Fuente de alimentación | Mando | Entrega 24 V DC para mando, pilotos y entradas/salidas de PLC |
| Pulsadores de encendido y apagado | Mando | Órdenes momentáneas: marcha (normalmente abierto) y parada (normalmente cerrado) |
| Pulsador de emergencia | Mando y seguridad | Hongo con enclavamiento mecánico y contacto normalmente cerrado para la parada de emergencia |
| Selector | Mando | Elegir el modo de operación, por ejemplo manual o automático, local o remoto |
| Pilotos indicadores | Mando | Señalización del estado de la máquina con el código de colores de la IEC 60204-1 |
| Riel DIN omega | Montaje | Soporte normalizado de 35 mm para los equipos del tablero |
| Borneras DIN y bornera de tierra | Conexión | Puntos ordenados y marcados de conexión entre el tablero y el campo; la de tierra conecta el conductor de protección (PE) |
| Motor AC | Carga | Motor de inducción trifásico que se arranca, protege y controla |

Circuitos típicos de práctica: arranque directo con enclavamiento, inversión de giro con enclavamiento eléctrico, arranque estrella-triángulo, arranque con arrancador suave y control de velocidad con variador, comandados por pulsadores o por PLC.

```mermaid
flowchart LR
    subgraph Mando["Circuito de mando"]
        direction LR
        F["Fuente / fase de mando"] --> PE["Paro de emergencia<br/>(NC)"] --> PA["Parada<br/>(NC)"] --> MA["Marcha (NA)<br/>en paralelo con<br/>contacto auxiliar K1"] --> RT["Contacto del<br/>relé térmico (NC)"] --> B["Bobina<br/>contactor K1"]
    end
    subgraph Potencia["Circuito de potencia"]
        direction LR
        L["Red L1, L2, L3"] --> Q["Minibreaker o<br/>guardamotor"] --> K["Contactos<br/>principales K1"] --> T["Relé térmico"] --> M["Motor 3~"]
    end
    B -. "acciona" .-> K
    T -. "abre su contacto" .-> RT
```

<p align="center"><sub>Arranque directo: el circuito de mando energiza la bobina del contactor y sus contactos principales conectan el motor.</sub></p>

### 2. Conexiones de potencia para motores

- Alimentación **monofásica** y **trifásica**: selección de conductores y protecciones según la corriente del motor.
- Placa de características del motor: tensión, corriente, potencia, factor de potencia y velocidad nominal.
- Conexión en **estrella** o **triángulo** en la bornera del motor según la tensión de la red.
- Puesta a tierra del motor y del tablero.
- Cableado de potencia entre variador o drive y motor; separación de cables de potencia y de señal.

> [!CAUTION]
> Todo trabajo de cableado se hace **sin tensión**, con el tablero desenergizado y verificado. Antes de energizar, el docente o el monitor revisa el montaje.

### 3. Neumática y electroneumática

El panel SMC del laboratorio permite montar circuitos con unidad de mantenimiento (filtro, regulador y lubricador), válvulas, electroválvulas y cilindros de simple y doble efecto. Se diseñan secuencias, primero con mando neumático y luego electroneumático, gobernadas por un PLC con sensores de final de carrera.

### 4. PLC y PAC de distintas marcas

Los principios son los mismos en todas las marcas: entradas, salidas, ciclo de escaneo, tags o variables y los lenguajes de la IEC 61131-3. Lo que cambia es el entorno de programación. Trabajar con varias marcas te prepara para lo que encuentres en la industria.

| Marca | Entorno de programación | Uso en el laboratorio |
| --- | --- | --- |
| Allen-Bradley (Rockwell Automation) | Studio 5000 Logix Designer, RSLinx Classic | PAC CompactLogix con control de movimiento integrado; Servomecanismos y Comunicaciones Industriales y SCADA |
| Siemens | TIA Portal | Control discreto y comunicaciones |
| Schneider Electric | EcoStruxure (según el modelo del controlador) | Control discreto y comunicaciones |

Lenguajes: Ladder (LD), texto estructurado (ST), bloques de funciones (FBD) y diagrama de funciones secuenciales (SFC), con especificación previa en **Grafcet**.

### 5. Control de movimiento y servomecanismos

Configuración de PAC, servodrives y servomotores; escalado de ejes, sintonía, perfiles trapezoidales y S-curve, engranaje electrónico y secuencias de varios ejes coordinados. Es el eje del curso **[Servomecanismos](servomecanismos/README.md)**.

### 6. Comunicaciones industriales y SCADA

Redes EtherNet/IP, servidores y clientes OPC DA y OPC UA, Modbus, MQTT y arquitecturas IIoT. Supervisión con HMI y con tableros SCADA en Node-RED: operación, estados, alarmas e históricos. Integración de PLC con robots ABB (en el LABSIR). Es el eje del curso **[Comunicaciones Industriales y SCADA](comunicaciones-industriales-y-scada/README.md)**.

### 7. Gemelos digitales y puesta en marcha virtual

Un gemelo digital es un modelo virtual de la máquina que se conecta al controlador real o emulado. Permite probar el programa antes de tocar el equipo físico. En el laboratorio se usan Siemens NX Mechatronics Concept Designer (MCD) con Logix Emulate, y Factory I/O.

## Cursos

| Curso | Código | Docente | Contenido en este repositorio |
| --- | --- | --- | --- |
| **[Servomecanismos](servomecanismos/README.md)** | 2017288 | Víctor Hugo Grisales Palacio | Proyecto académico, proyecto industrial (formadora de cajas con gemelo digital), proyecto final (etiquetadora de cajas con PAC y servos reales) y guías de configuración de PAC y servomecanismos |
| **[Comunicaciones Industriales y SCADA](comunicaciones-industriales-y-scada/README.md)** | 2027339 | Eduardo Barrera Gualdrón | PLC y control discreto, integración PLC–robot ABB–SCADA, comunicaciones industriales e IIoT |

## Estructura del repositorio

```text
LAM-UN/
├── README.md                                 ← estás aquí
├── servomecanismos/
│   ├── 01-proyecto-academico/
│   ├── 02-proyecto-industrial/               formadora de cajas con gemelo digital
│   ├── 03-proyecto-final/                    etiquetadora de cajas: PAC, 3 servos y gemelo
│   ├── guias-pac-y-servomecanismos/          instalación de software y guías 0 a 6
│   └── recursos/                             referencias y glosario
└── comunicaciones-industriales-y-scada/
    ├── modulo-1-plc-y-control-discreto/
    ├── modulo-2-robot-abb-y-scada/
    ├── modulo-3-comunicaciones-e-iiot/
    └── proyecto-final/
```

## Normas del laboratorio

> [!WARNING]
> Ningún tablero se energiza y ningún eje se mueve sin la autorización del docente o del monitor.

- Uso obligatorio de elementos de protección personal, según la señalización del laboratorio.
- Se cablea y se modifica un tablero **solo sin tensión**. Antes de energizar, el montaje lo revisa el docente o el monitor.
- Conoce la ubicación de los pulsadores de emergencia antes de empezar.
- Antes de descargar un programa, confirma el número de PAC y la IP rotulados en el tablero asignado a tu equipo.
- Al terminar: controladores en modo *Program*, fuera de línea, equipos desenergizados y puesto ordenado.
- Reporta cualquier falla al monitor o al ingeniero laboratorista; no intentes reparar el equipo.

## Equipo docente y créditos

- **Director del laboratorio:** profesor Víctor Hugo Grisales Palacio ([vhgrisalesp@unal.edu.co](mailto:vhgrisalesp@unal.edu.co)).
- **Comunicaciones Industriales y SCADA:** profesor Eduardo Barrera Gualdrón.
- **Monitor de Servomecanismos:** Jorge Nicolás Garzón Acevedo.
- **Material base de Servomecanismos:**
  - *Guías para Control de Movimiento de Servomecanismos usando la Plataforma Industrial CompactLogix de Allen Bradley* (2015). Elaboradas por los estudiantes asistentes Edgar Hernando Sepúlveda Oviedo y David Andrés Sáenz Ardila, con el ingeniero laboratorista Kevin Andrés Pulido, bajo la dirección del profesor Víctor Hugo Grisales Palacio.
  - *Guía de Box Forming Motion Control Project* (actualización 2023). Autores: Heriberto Forero Correa y Víctor Hugo Grisales Palacio.

¿Encontraste un error o algo no funciona como dice una guía? Abre un [*issue*](https://github.com/Nicolas-Eule/Laboratorio_Automatizaci-n_de_Maquinas_UNAL/issues) indicando la guía, el paso y lo que observaste.
