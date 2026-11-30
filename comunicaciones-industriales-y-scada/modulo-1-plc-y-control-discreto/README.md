# Módulo I · PLC y control discreto: *Controlar*

[← Comunicaciones Industriales y SCADA](../README.md) · Siguiente: [Módulo II →](../modulo-2-robot-abb-y-scada/README.md)

**Semanas 1–5 · Laboratorio de Automatización de Máquinas (411-101)**<br>
Tecnologías: PLC Allen-Bradley, Studio 5000 Logix Designer, RSLinx Classic, Factory I/O, OPC DA

**Resultado de aprendizaje · RA1 Control:** analizar, representar mediante GRAFCET y programar en Ladder un proceso discreto, verificando su operación con PLC y Factory I/O.

## Para qué te sirve

El control discreto (encender, detener, contar, temporizar, secuenciar) es la mayor parte de la lógica de cualquier máquina. Un ingeniero que sabe pasar de una descripción del proceso a una tabla de E/S, de ahí a un GRAFCET y de ahí a Ladder, puede programar, leer y depurar el control de casi cualquier equipo industrial, sin importar la marca del PLC.

## Contenidos

- Arquitectura de automatización industrial e introducción a **ISA-95**.
- Hardware del PLC, señales digitales, direccionamiento de entradas y salidas; fundamentos de **Ladder**.
- Lógica combinacional y secuencial: temporizadores, contadores, enclavamientos, arranque y parada.
- **GRAFCET**: descripción funcional (nivel 1), tecnológica (nivel 2) y su relación con la implementación en Ladder (nivel 3).
- Comunicación **Factory I/O – RSLinx** mediante **OPC DA**; pruebas con escenas virtuales y con PLC físicos cuando corresponda.

## Del proceso al programa

```mermaid
flowchart LR
    P["Proceso<br/>descripción del<br/>funcionamiento"] --> IO["Tabla de E/S<br/>sensores, actuadores,<br/>direcciones"]
    IO --> G1["GRAFCET nivel 1<br/>funcional:<br/>qué hace"]
    G1 --> G2["GRAFCET nivel 2<br/>tecnológico:<br/>con qué señales"]
    G2 --> LD["Ladder<br/>nivel 3:<br/>implementación"]
    LD --> V["Validación<br/>Factory I/O<br/>y PLC físico"]
    V -. "corrige" .-> G2
```

### Cómo se conecta el PLC con la escena virtual

```mermaid
flowchart LR
    FIO["Factory I/O<br/>escena 3D<br/>sensores y actuadores"] <-- "cliente OPC DA" --> RS["RSLinx Classic<br/>servidor OPC DA<br/>(topic del PLC)"]
    RS <-- "EtherNet/IP" --> PLC["PLC Allen-Bradley<br/>físico o emulado"]
```

Es la misma arquitectura que usa el gemelo digital de Servomecanismos con NX MCD; la [guía de instalación 03](../../servomecanismos/guias-pac-y-servomecanismos/00-instalacion-software/03-opc-da-y-nx-mcd.md) explica cómo crear el *topic* OPC en RSLinx y verificar los tags con un cliente de prueba.

### Arranque y parada con enclavamiento

El primer circuito de cualquier curso de PLC, y el mismo que se cablea con contactores en un tablero de control de motores:

```text
     Arranque     Parada      Motor
|----[ ]-----+----[/]-------( )----|
|            |                     |
|    Motor   |                     |
|----[ ]-----+                     |
```

El contacto del propio `Motor` en paralelo con `Arranque` mantiene la bobina energizada al soltar el pulsador (enclavamiento). `Parada` debe venir de un pulsador **normalmente cerrado** cableado al PLC: si el cable se corta, la máquina se detiene.

## Material de apoyo en este repositorio

| Tema | Dónde |
| --- | --- |
| Arquitectura PLC/PAC, red del laboratorio y pirámide ISA-95 | [Guía 0 de Servomecanismos](../../servomecanismos/guias-pac-y-servomecanismos/guia-0-arquitectura-y-laboratorio/README.md) |
| Crear un proyecto en Studio 5000 y configurar los módulos de E/S | [Guía 1 de Servomecanismos](../../servomecanismos/guias-pac-y-servomecanismos/guia-1-proyecto-y-modulos-io/README.md) |
| Lenguajes IEC 61131-3, tags, alias y símbolos de Ladder | [Guía 4 de Servomecanismos](../../servomecanismos/guias-pac-y-servomecanismos/guia-4-lenguajes-tags-y-estados-del-eje/README.md) |
| Secuencia por pasos con EQU y MOV | [Guía 6 de Servomecanismos](../../servomecanismos/guias-pac-y-servomecanismos/guia-6-secuencia-de-la-etiquetadora/README.md) |
| Tablero de control de motores | [Inicio del repositorio](../../README.md#1-tableros-eléctricos-y-control-de-motores) |

## Evidencia · Reto 1 (20 %)

Arquitectura, tabla de E/S, GRAFCET, programa en Ladder y video demostrativo del proceso funcionando en Factory I/O (y en el PLC físico cuando corresponda).

## Guías de práctica

> [!NOTE]
> Las guías de este módulo se publicarán en esta carpeta.
