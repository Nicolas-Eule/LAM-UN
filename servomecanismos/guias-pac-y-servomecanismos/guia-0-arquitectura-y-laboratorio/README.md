# Guía 0 · Arquitectura de control de movimiento y el laboratorio

[← Guías de PAC y servomecanismos](../README.md) · Siguiente: [Guía 1 · Proyecto y módulos de E/S →](../guia-1-proyecto-y-modulos-io/README.md)

*Basada en la Guía 0, Presentación General (v2, septiembre de 2015).*

## Objetivos

Al terminar esta guía podrás:

1. Explicar qué es el control de movimiento y qué hace cada elemento de la cadena controlador → drive → motor → mecanismo.
2. Diferenciar un PLC de un PAC y describir el CompactLogix 5370 L3 (1769-L30ERM) del laboratorio.
3. Leer el diagrama de red del laboratorio y ubicar cada equipo en la pirámide de automatización.
4. Reconocer las normas que rigen la programación de autómatas y la seguridad de máquinas.

## Para qué te sirve

| En los proyectos del curso | En tu vida profesional |
| --- | --- |
| En la formadora y en la etiquetadora vas a configurar un PAC, tres drives y tres ejes. Esta guía te da el mapa de esos equipos y de cómo se comunican antes de abrir Studio 5000. | La arquitectura PAC → drive → servomotor es la misma en todas las marcas: Rockwell (CompactLogix con Kinetix), Siemens (SIMATIC S7-1500 con SINAMICS sobre PROFINET) y Schneider Electric (Modicon con servodrives Lexium). Cuando llegues a una planta, lo primero que te pedirán es entender el diagrama de red y ubicar dónde está cada equipo. |

## 1. ¿Qué es el control de movimiento?

El control de movimiento (*motion control*) se encarga de que un eje llegue a una posición, a una velocidad o con un torque definidos, siguiendo una trayectoria en el tiempo. Lo usan robots, máquinas de empaque, CNC, bandas sincronizadas y casi cualquier máquina automática moderna.

```mermaid
flowchart LR
    subgraph PAC["PAC CompactLogix"]
        LOG["Lógica de la máquina<br/>(Ladder, Grafcet)"] --> PLAN["Planificador de<br/>trayectoria<br/>(MAM, MAJ, MAG…)"]
    end
    subgraph DRV["Servodrive Kinetix 350"]
        PL["Lazo de<br/>posición"] --> VL["Lazo de<br/>velocidad"] --> CL["Lazo de<br/>corriente"] --> INV["Etapa de<br/>potencia"]
    end
    PLAN -- "consigna de posición<br/>EtherNet/IP (CIP Motion)" --> PL
    INV --> MOT["Servomotor<br/>MPL"] --> MEC["Mecanismo<br/>y carga"]
    MOT -- "encoder" --> PL
    MOT -- "encoder" --> VL
```

<p align="center"><sub>Cadena de control de movimiento con lazos en cascada. El PAC decide <b>qué</b> movimiento hacer; el drive se encarga de <b>cumplirlo</b> cerrando los lazos.</sub></p>

Este esquema conecta con el Módulo 3 del curso: los lazos de posición, velocidad y corriente que sintonizas en teoría son los que el drive ejecuta en el laboratorio; el *autotune* de la [guía 3](../guia-3-escalado-y-puesta-en-marcha/README.md) calcula sus ganancias.

## 2. Disciplinas de control industrial

La Arquitectura Integrada de Rockwell Automation cubre en una misma plataforma varias disciplinas de control. Reconocerlas te ayuda a saber qué tipo de problema tienes enfrente.

<table>
  <tr>
    <td align="center" width="33%"><img src="img/f01-procesos-continuos.jpg" alt="Planta de proceso continuo" height="110"><br><b>Procesos continuos</b><br><sub>La materia prima entra y el producto sale sin interrupción. Ej.: control de temperatura de un horno.</sub></td>
    <td align="center" width="33%"><img src="img/f02-control-discreto.jpg" alt="Línea de embotellado" height="110"><br><b>Control discreto</b><br><sub>Se manipulan unidades individuales con una secuencia de operaciones. Ej.: embotellado, mecanizado.</sub></td>
    <td align="center" width="33%"><img src="img/f03-procesos-por-lotes.jpg" alt="Tanques de producción por lotes" height="110"><br><b>Procesos por lotes (<i>batch</i>)</b><br><sub>Recetas ejecutadas por etapas y lotes trazables. Ej.: alimentos, farmacéutica.</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="img/f04-control-de-movimiento.jpg" alt="Transportador de rodillos" height="110"><br><b>Control de movimiento</b><br><sub>Posición, velocidad y torque de ejes con servomotores. Es el foco de estas guías.</sub></td>
    <td align="center"><img src="img/f05-control-de-variadores.jpg" alt="Planta de tratamiento de agua" height="110"><br><b>Control de variadores</b><br><sub>Velocidad y torque de motores con variadores de frecuencia. Ej.: bombas, ventiladores, bandas.</sub></td>
    <td align="center"><img src="img/f06-seguridad-integrada.jpg" alt="Planta siderúrgica" height="110"><br><b>Seguridad integrada</b><br><sub>Funciones de seguridad (cortinas de luz, paros de emergencia) con controladores y drives certificados.</sub></td>
  </tr>
</table>

<p align="center"><sub>Imágenes: Guía 0 (2015), material de Rockwell Automation.</sub></p>

Las tecnologías de la plataforma son: **Logix** (controladores), **Kinetix** (control de movimiento), **PowerFlex** (variadores de frecuencia), **Stratix** (switches de red industrial) y **View** (HMI como PanelView).

## 3. PLC y PAC

<p align="center"><img src="img/f07-programmable-automation-controller-pac.png" alt="Controladores de la familia CompactLogix" width="260"></p>

Un **PLC** (*Programmable Logic Controller*) es un computador industrial programable que ejecuta lógica de control de forma cíclica y confiable; reemplazó a los tableros de relés. Un **PAC** (*Programmable Automation Controller*) es su evolución: mantiene la robustez del PLC y suma capacidades de un computador, como varias tareas, manejo de datos estructurados, comunicaciones abiertas y control de movimiento integrado.

| Característica | PLC clásico | PAC |
| --- | --- | --- |
| Memoria y datos | Direcciones fijas (por ejemplo `N7:0`, `I:1/0`) | **Tags** con nombre y tipos de datos definidos por el usuario |
| Disciplinas | Principalmente lógica discreta | Discreta, proceso, movimiento y seguridad en un mismo controlador |
| Arquitectura | Más cerrada | Abierta y modular |
| Comunicaciones | Pocos puertos, a menudo propietarios | Varios puertos integrados; EtherNet/IP, OPC, Modbus y otros |
| Integración con TI | Limitada | Bases de datos, servidores y supervisión |

> [!NOTE]
> En la industria la frontera es difusa y muchos fabricantes llaman PLC a lo que aquí se llama PAC (por ejemplo, el SIMATIC S7-1500 de Siemens). Lo importante es reconocer las capacidades, no el nombre.

## 4. El CompactLogix 5370 L3 · 1769-L30ERM

<p align="center"><img src="img/f08-plataforma-compact-logix.png" alt="Controlador CompactLogix 5370 L3 con módulos de E/S" width="260"></p>

Es el controlador de cada tablero del laboratorio. La "M" final de la referencia indica que tiene **control de movimiento integrado** sobre EtherNet/IP.

| Característica | Detalle |
| --- | --- |
| Puertos | Dos EtherNet/IP (permiten topología lineal o en anillo) y uno USB |
| Movimiento | Ejes integrados sobre EtherNet/IP (CIP Motion), como los Kinetix 350 del laboratorio |
| E/S locales | Módulos Compact I/O 1769 conectados al bus del controlador |
| Memoria no volátil | Tarjeta SD (1784-SD1 o 1784-SD2) |
| Respaldo | Almacenamiento interno de energía en lugar de batería |
| Programación | Studio 5000 Logix Designer |

### Composición de un tablero del laboratorio

<p align="center"><img src="img/f11-diagrama-de-red.jpg" alt="Diagrama de red del laboratorio: dos PanelView Plus (A), un computador (B), ocho tableros con PAC (C) conectados por EtherNet/IP, y un drive (D) con su servomotor (E); detalle de los módulos de un tablero numerados del 1 al 7" width="100%"></p>
<p align="center"><sub>Diagrama de red del laboratorio. Fuente: Guía 0 (2015).</sub></p>

| Letra | Equipo |
| --- | --- |
| A | Terminales HMI PanelView Plus |
| B | Computador de programación |
| C | Tableros con PAC CompactLogix 1769-L30ERM (ocho en el laboratorio) |
| D | Servodrive Kinetix 350 (2097-V31PR2-LM) |
| E | Servomotor MPL-A230P-HJ72AA |

> [!NOTE]
> **Corrección a la guía de 2015.** El texto original listaba A = PanelView, B = PAC, C = Driver y D = Servomotor, que no coincide con las letras de la figura. La tabla de arriba sigue la figura.

Módulos de un tablero, de izquierda a derecha (números 1 a 7 de la figura):

| # | Módulo | Comentario |
| --- | --- | --- |
| 1 | Controlador 1769-L30ERM | Slot 0 |
| 2 | Escáner DeviceNet | Red de campo heredada |
| 3 | Entradas análogas | |
| 4 | Salidas análogas | |
| 5 | Fuente de alimentación del bus | No ocupa número de slot |
| 6 | Entradas digitales (1769-IQ16) | Usadas en la botonera del proyecto final |
| 7 | Salidas digitales (1769-OW8) | Testigos y salida de pegante |

Esta distribución explica por qué, en la [guía 1](../guia-1-proyecto-y-modulos-io/README.md), las entradas digitales quedan en el slot 4 y las salidas en el slot 5: la fuente no cuenta como slot.

## 5. Studio 5000

**Studio 5000 Logix Designer** es el entorno donde se configura el hardware, se escriben los programas, se configuran los ejes y se diagnostica el controlador en línea. Es la evolución de RSLogix 5000. Trabaja junto con **RSLinx Classic**, que maneja las comunicaciones entre el computador y los equipos de la red.

<p align="center"><img src="img/f09-postulados-de-diseno-de-software.jpg" alt="Postulados de diseño de Studio 5000: organización del sistema, automatización modular, gestión de bibliotecas, información accionable, seguridad, gestión de dispositivos, ingeniería colaborativa, diseño virtual" width="70%"></p>

```mermaid
flowchart LR
    PC["Studio 5000<br/>(proyecto .ACD)"] -- "descarga / en línea" --> LINX["RSLinx Classic<br/>(driver de red)"]
    LINX -- "EtherNet/IP" --> PAC["PAC 1769-L30ERM<br/>(firmware)"]
```

> [!IMPORTANT]
> La versión de Studio 5000 y la revisión de firmware del controlador deben coincidir en su número mayor. Un proyecto v32 solo se descarga a un controlador con firmware 32.x. Por eso, en la [guía 1](../guia-1-proyecto-y-modulos-io/README.md), lo primero es confirmar la revisión del PAC de tu tablero.

## 6. La pirámide de automatización

<p align="center"><img src="img/f10-estructura-jerarquica-de-automatizacion.png" alt="Estructura jerárquica de automatización: planeación, producción, ejecución, supervisión, control de grupo y unidad, campo, sensores y actuadores" width="70%"></p>
<p align="center"><sub>Estructura jerárquica de automatización. Fuente: Kirrmann, H., <i>Industrial Automation</i>, EPFL, 2009, citado en la Guía 0.</sub></p>

| Nivel | Función | Equipos del laboratorio |
| --- | --- | --- |
| Gestión / empresa | Planeación, pedidos, MES | — (se trabaja en Comunicaciones Industriales y SCADA) |
| Supervisión | Visualización, alarmas, tendencias | PanelView Plus, tendencias de Studio 5000, gemelo digital |
| Control | Lógica y control de máquina o celda | PAC CompactLogix 1769-L30ERM |
| Campo | Sensores y actuadores | Servomotores MPL con encoder, drives Kinetix 350, sensores y botoneras |

## 7. Normas que debes conocer

| Norma | Tema | Por qué te importa |
| --- | --- | --- |
| **IEC 61131** | Controladores programables. Partes: 1 información general, 2 equipos y ensayos, **3 lenguajes de programación**, 4 guía de usuario, 5 comunicaciones, 6 seguridad funcional, 7 control difuso, 8 guía de aplicación de los lenguajes, 9 interfaz IO-Link, 10 intercambio en XML | Define cómo se programan los autómatas de cualquier marca |
| **IEC 61131-3** (ed. 4, 2025) | Lenguajes: LD (Ladder), FBD (bloques de funciones), ST (texto estructurado), SFC (diagrama de funciones secuenciales) | La lista de instrucciones (IL) se declaró obsoleta en la edición 3 (2013) y se retiró en la 4 |
| **IEC 60848** | Grafcet | Lenguaje de especificación de secuencias usado en los proyectos |
| **IEC 60204-1** | Equipo eléctrico de las máquinas | Paros, colores de pulsadores y pilotos, circuitos de mando |
| **ISO 13849-1 / IEC 62061** | Seguridad funcional de máquinas | Cómo se diseñan funciones de seguridad confiables, como el Safe Torque-Off del drive |
| **ISO 13850** | Función de parada de emergencia | Requisitos del pulsador y del circuito de paro de emergencia |

> [!NOTE]
> **Actualización respecto a 2015.** La guía original citaba las ediciones de 2000 a 2007 de la IEC 61131 y listaba IL como lenguaje vigente.

## 8. Cómo están organizadas las guías

```mermaid
flowchart LR
    G0["Guía 0<br/>Arquitectura y<br/>laboratorio"] --> E1
    subgraph E1["Etapa 1 · Configuración de hardware y software"]
        G1["Guía 1<br/>Proyecto y<br/>módulos de E/S"] --> G2["Guía 2<br/>Drives, grupo<br/>y ejes"] --> G3["Guía 3<br/>Escalado y<br/>puesta en marcha"]
    end
    E1 --> E2
    subgraph E2["Etapa 2 · Programación de movimiento"]
        G4["Guía 4<br/>Lenguajes, tags y<br/>estados del eje"] --> G5["Guía 5<br/>Instrucciones de<br/>movimiento"] --> G6["Guía 6<br/>Secuencia de la<br/>etiquetadora"]
    end
```

Al final de las seis guías habrás programado una rutina de **control de movimiento coordinado de tres ejes**: la etiquetadora de cajas del [proyecto final](../../03-proyecto-final/README.md).

## Preguntas de revisión

1. Consulta en manuales de fabricantes, textos académicos o artículos una definición de control de movimiento (*motion control*). Cita las fuentes.
2. Consulta la norma IEC 61131-3: su alcance y sus lenguajes, con el significado de cada sigla (por ejemplo, LD: *Ladder Diagram*). Cita las fuentes.
3. En la figura de la cadena de control de movimiento, ¿qué lazos cierra el drive y qué hace el PAC? ¿Por qué no conviene cerrar el lazo de corriente en el PAC?
4. Ubica en la pirámide de automatización los equipos que usarás en el proyecto industrial (controlador emulado, gemelo digital, tendencias).

## Referencias

- Rockwell Automation. *Integrated Architecture* y *Sistema de control CompactLogix*. Documentación en [rockwellautomation.com](https://www.rockwellautomation.com).
- Rockwell Automation. [1769-L30ERM, ficha de producto](https://www.rockwellautomation.com/en-us/products/details.1769-L30ERM.html).
- Erickson, K. *Allen-Bradley PLCs: An Emphasis on Design and Application*. Dogwood Valley Press, 2013.
- Kirrmann, H. *Industrial Automation*, curso de maestría, EPFL, 2009.
- IEC 61131-3:2025. *Programmable controllers – Part 3: Programming languages*.
