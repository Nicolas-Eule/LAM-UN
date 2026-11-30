# Guías de PAC y servomecanismos

[← Servomecanismos](../README.md)

Estas guías enseñan a configurar y programar la plataforma de control de movimiento del laboratorio: el PAC **CompactLogix 5370 L3 (1769-L30ERM)**, los drives **Kinetix 350** y los servomotores **MP-Series (MPL-A230P)**, con **Studio 5000 Logix Designer**. Son la base del [proyecto industrial](../02-proyecto-industrial/README.md) y del [proyecto final](../03-proyecto-final/README.md).

Las guías 0 a 6 son la versión actualizada de las *Guías para Control de Movimiento de Servomecanismos usando la Plataforma Industrial CompactLogix de Allen-Bradley* (2015). Cada guía contiene **todas las figuras de la guía original**, en el orden del procedimiento, para que puedas seguir el paso a paso, y agrega explicaciones, gráficas, correcciones técnicas y preguntas. La sección de instalación reúne las guías de instalación y uso del software del laboratorio.

## Mapa de las guías

```mermaid
flowchart TB
    I["00 · Instalación del software"]
    subgraph E1["Etapa 1 · Configuración de hardware y software"]
        direction LR
        G0["Guía 0<br/>Arquitectura"] --> G1["Guía 1<br/>Proyecto y E/S"] --> G2["Guía 2<br/>Drives y ejes"] --> G3["Guía 3<br/>Escalado y puesta<br/>en marcha"]
    end
    subgraph E2["Etapa 2 · Programación de movimiento"]
        direction LR
        G4["Guía 4<br/>Lenguajes, tags y<br/>estados del eje"] --> G5["Guía 5<br/>Instrucciones de<br/>movimiento"]
    end
    subgraph E3["Etapa 3 · Aplicación coordinada"]
        G6["Guía 6<br/>Secuencia de la<br/>etiquetadora"]
    end
    E1 --> E2 --> E3
    I -.-> PI(["Proyecto industrial · formadora de cajas"])
    E2 -.-> PI
    E3 -.-> PF(["Proyecto final · etiquetadora de cajas"])
```

| Guía | Tema | Aprendes a | Hardware real |
| --- | --- | --- | --- |
| [00 · Instalación del software](00-instalacion-software/README.md) | Máquina virtual, Studio 5000, Logix Emulate, RSLinx, OPC DA y NX MCD | Dejar listo el entorno de simulación y el gemelo digital | No |
| [Guía 0 · Arquitectura y laboratorio](guia-0-arquitectura-y-laboratorio/README.md) | Control de movimiento, PLC y PAC, red del laboratorio, pirámide de automatización | Reconocer cada equipo de la estación y su papel | Observación |
| [Guía 1 · Proyecto y módulos de E/S](guia-1-proyecto-y-modulos-io/README.md) | Proyecto en Studio 5000, controlador, CIP Sync, módulos 1769 | Crear el proyecto y configurar el hardware del PAC | Sí |
| [Guía 2 · Drives y ejes](guia-2-drives-y-ejes/README.md) | Kinetix 350, grupo de movimiento, ejes CIP, catálogo del motor | Agregar los drives y los tres ejes y asociarles el motor | Sí |
| [Guía 3 · Escalado y puesta en marcha](guia-3-escalado-y-puesta-en-marcha/README.md) | Escalado, límites, pruebas de conexión, polaridad, sintonía | Poner en marcha cada eje con unidades de ingeniería y sintonía verificada | Sí |
| [Guía 4 · Lenguajes, tags y estados del eje](guia-4-lenguajes-tags-y-estados-del-eje/README.md) | IEC 61131-3, Ladder, tags, alias, UDT, MSO, MSF, MAFR, MGS | Habilitar, detener y recuperar los ejes desde el programa | Sí (o emulado) |
| [Guía 5 · Instrucciones de movimiento](guia-5-instrucciones-de-movimiento/README.md) | MAS, MAH, MAJ, MAM, MAG; trapezoidal y curva S | Mover los ejes y engranarlos; leer el error de seguimiento | Sí (o emulado) |
| [Guía 6 · Secuencia de la etiquetadora](guia-6-secuencia-de-la-etiquetadora/README.md) | EQU, MOV, GEQ, LEQ; secuencia por pasos con tres ejes | Programar la secuencia completa de una máquina | Sí (o emulado) |

## Cómo está organizada cada guía

1. **Objetivos** y **para qué te sirve**: en los proyectos del curso y en tu vida como ingeniero.
2. **Conceptos clave**, con diagramas y gráficas.
3. **Procedimiento** paso a paso, con todas las capturas de las guías de 2015.
4. **Correcciones a la guía de 2015**, marcadas como notas: lo que cambió en el software o lo que estaba técnicamente mal.
5. **Verificación**, **preguntas** y **referencias**.

> [!IMPORTANT]
> Las capturas son de Studio 5000 de 2015. En versiones recientes algunos menús cambiaron de lugar o de nombre; las guías lo indican cuando lo saben. Si encuentras una diferencia que no está documentada, repórtala al monitor para incluirla.

## Ruta para el proyecto industrial

El proyecto industrial se hace con el **controlador emulado** y el **gemelo de la formadora**; no usa los servos reales.

| Orden | Guía | Para qué |
| --- | --- | --- |
| 1 | [00 · Instalación del software](00-instalacion-software/README.md) | Todo el proyecto corre en la máquina virtual |
| 2 | [Guía 0](guia-0-arquitectura-y-laboratorio/README.md) | Entender la arquitectura PAC, drive, motor |
| 3 | [Guía 4](guia-4-lenguajes-tags-y-estados-del-eje/README.md) | Leer el programa base: Ladder, tags, habilitación y paradas |
| 4 | [Guía 5](guia-5-instrucciones-de-movimiento/README.md) | Completar los MAM y MAS de la formadora y leer las tendencias |

Después sigue la [ruta del proyecto industrial](../02-proyecto-industrial/README.md).

## Ruta para el proyecto final

El proyecto final se hace con el **PAC físico**, los **tres servos reales** y el gemelo de la etiquetadora. Haz las guías en orden: cada una parte del proyecto de la anterior. Después, el [proyecto final](../03-proyecto-final/README.md) lo resuelve tu equipo por su cuenta, con lo aprendido aquí y en la instalación y el proyecto industrial.

| Orden | Guía | Resultado que llevas al proyecto final |
| --- | --- | --- |
| 1 | [Guía 0](guia-0-arquitectura-y-laboratorio/README.md) | Conoces la estación y su red |
| 2 | [Guía 1](guia-1-proyecto-y-modulos-io/README.md) | Proyecto del PAC con sus módulos de E/S |
| 3 | [Guía 2](guia-2-drives-y-ejes/README.md) | Los tres drives y los tres ejes en un grupo de movimiento |
| 4 | [Guía 3](guia-3-escalado-y-puesta-en-marcha/README.md) | Ejes escalados en cm, con límites, polaridad verificada y sintonía |
| 5 | [Guía 4](guia-4-lenguajes-tags-y-estados-del-eje/README.md) | Habilitación, paradas y reinicio de fallas |
| 6 | [Guía 5](guia-5-instrucciones-de-movimiento/README.md) | Home, jog, movimientos a posición y engranaje |
| 7 | [Guía 6](guia-6-secuencia-de-la-etiquetadora/README.md) | Secuencia por pasos de la etiquetadora con los servos reales |
| 8 | [Proyecto final](../03-proyecto-final/README.md) | La etiquetadora conectada a su gemelo digital, diseñada por tu equipo |

> [!CAUTION]
> Antes de mover un servo real lee [seguridad y reglas de la estación](../03-proyecto-final/01-seguridad-y-reglas.md). Las paradas programadas de las guías 4 a 6 (MGS, MAS, MSF) **no** son funciones de seguridad.

## Hardware de referencia

| Equipo | Referencia |
| --- | --- |
| PAC | CompactLogix 5370 L3, 1769-L30ERM (movimiento integrado en EtherNet/IP) |
| Entradas digitales | 1769-IQ16 (slot 4) |
| Salidas digitales | 1769-OW8, relé (slot 5) |
| Drives | Kinetix 350, 2097-V31PR2-LM, con Safe Torque Off |
| Servomotores | MP-Series MPL-A230P-HJ72AA |
| Software | Studio 5000 Logix Designer, RSLinx Classic |

Recursos del curso: [referencias y tabla de correspondencia con las guías de 2015](../recursos/referencias.md) · [glosario](../recursos/glosario.md).
