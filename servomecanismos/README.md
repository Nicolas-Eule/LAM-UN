# Servomecanismos (2017288)

[← Inicio del repositorio](../README.md)

**Programa de Ingeniería Mecatrónica · Facultad de Ingeniería · v2026-2S**<br>
Profesor: Víctor Hugo Grisales Palacio ([vhgrisalesp@unal.edu.co](mailto:vhgrisalesp@unal.edu.co)) · Monitor: Jorge Nicolás Garzón Acevedo

| Grupo | Jueves | Viernes |
| --- | --- | --- |
| 1 | 9–11 h · 411-101 Laboratorio de Automatización de Máquinas | 11–13 h · 401-205 Ed. Julio Garavito Armero |
| 2 | 11–13 h · 411-101 Laboratorio de Automatización de Máquinas | 11–13 h · 401-205 Ed. Julio Garavito Armero |

## De qué se trata el curso

Un servomecanismo es un mecanismo controlado: un motor, una transmisión y una carga que siguen una trayectoria gracias a un lazo de control. Diseñarlo exige juntar mecanismos, modelado de actuadores, control automático y electrónica de potencia. Este curso articula esas áreas para seleccionar, implementar y configurar servomecanismos, desde el prototipo de laboratorio hasta una máquina industrial multieje.

```mermaid
flowchart LR
    REF["Trayectoria<br/>deseada"] --> C["Controlador<br/>PID + feedforward<br/>(PLC/PAC)"]
    C --> D["Servodrive<br/>electrónica de potencia"]
    D --> M["Servomotor"]
    M --> T["Transmisión<br/>reductor, tornillo, banda"]
    T --> L["Carga<br/>mecanismo"]
    M -- "encoder" --> C
```

<p align="center"><sub>Elementos de un servomecanismo. Cada módulo del curso estudia uno o varios de estos bloques.</sub></p>

**Objetivo:** al finalizar el curso podrás analizar, diseñar, implementar y validar sistemas de control de movimiento, integrando sus componentes mecánicos, electrónicos, de control y de computación en prototipos de laboratorio y aplicaciones industriales multieje. También desarrollarás capacidades profesionales para trabajar en equipo, gestionar proyectos y sustentar técnicamente tus soluciones.

## Módulos y resultados de aprendizaje

| Módulo | Semanas | Contenido | Resultado de aprendizaje |
| --- | --- | --- | --- |
| Transversal | 1–16 | Trabajo en equipo, gestión de proyecto y comunicación profesional | **RA1**: contribuir a la solución de problemas, la gestión de proyecto y la comunicación profesional en automatización orientada al control de movimiento |
| **1. Consideraciones mecánicas y mecanismos** | 5 | Cinemática y dinámica, cadenas cinemáticas, fórmula de Grübler, transmisiones, reductores, cargas reflejadas, ecuaciones generalizadas de movimiento, generación de trayectorias, selección de servomotores | **RA2**: dimensionar un servomotor para una aplicación cíclica según relación de inercia, torque y velocidad dinámicos |
| **2. Principios y modelado de actuadores** | 3 | Motores DC de imán permanente, AC asincrónicos y sincrónicos, brushless, paso a paso; modelado del motor DC; estimación experimental de parámetros y función de transferencia | **RA3**: modelar y simular un motor DC que mueve un mecanismo como actuador electromecánico de un sistema de control de movimiento |
| **3. Control de movimiento** | 4 | Desempeño, lazo cerrado, PID, aspectos computacionales, control de posición, velocidad y torque, sintonía, feedforward, control industrial de servomecanismos, Ladder y Grafcet, instrucciones de movimiento | **RA4**: controlar con buen desempeño, programar en un autómata y validar una aplicación industrial con tres ejes de movimiento, dos de ellos sincronizados |
| **4. Electrónica de potencia** | 3 | SCR, TRIAC, BJT, MOSFET, IGBT, PWM, puente H, conmutación, accionamiento de motores DC y AC, variadores de frecuencia y drivers | **RA5**: analizar la conmutación en circuitos de conversión AC-DC y DC-DC que manejan motores en control de movimiento |

## Los proyectos del curso

El curso usa **aprendizaje basado en problemas orientado a proyectos (PBL)**. Cada proyecto resuelve un problema real de movimiento controlado, y cada uno se apoya en el anterior.

```mermaid
flowchart LR
    A["01 · Proyecto académico<br/>Mecanismo controlado:<br/>dimensionar, modelar,<br/>controlar y simular"] --> B["02 · Proyecto industrial<br/>Formadora de cajas:<br/>PAC emulado +<br/>gemelo digital"]
    B --> C["03 · Proyecto final<br/>Etiquetadora de cajas:<br/>PAC físico + 3 servos +<br/>gemelo digital"]
    G["Guías de PAC y<br/>servomecanismos<br/>(instalación y guías 0 a 6)"] -.-> B
    G -.-> C
```

| Carpeta | Proyecto | Qué resuelves | Módulos | Apoyo |
| --- | --- | --- | --- | --- |
| [01-proyecto-academico](01-proyecto-academico/README.md) | Mecanismo controlado | Integrar componentes básicos, modelo, control y simulación de un servomecanismo | 1, 2 y 3 | Clases y enunciado en Classroom |
| [02-proyecto-industrial](02-proyecto-industrial/README.md) | Formadora de cajas | Programar en Ladder la secuencia de 3 ejes y sus perfiles de movimiento, validándola con el gemelo digital y un controlador emulado | 3 | [Instalación de software](guias-pac-y-servomecanismos/00-instalacion-software/README.md), guías [0](guias-pac-y-servomecanismos/guia-0-arquitectura-y-laboratorio/README.md), [4](guias-pac-y-servomecanismos/guia-4-lenguajes-tags-y-estados-del-eje/README.md) y [5](guias-pac-y-servomecanismos/guia-5-instrucciones-de-movimiento/README.md) |
| [03-proyecto-final](03-proyecto-final/README.md) | Etiquetadora de cajas | Configurar y programar desde cero el PAC y 3 servomotores reales, coordinados con su gemelo digital | 3 y 4 | Todas las [guías de PAC y servomecanismos](guias-pac-y-servomecanismos/README.md) |
| [guias-pac-y-servomecanismos](guias-pac-y-servomecanismos/README.md) | — | Instalación del software y guías 0 a 6 de configuración y programación del PAC CompactLogix y los servos Kinetix | 3 | — |

> [!NOTE]
> **Cómo está pensado el material.** Las guías de instalación y uso del software, las guías 0 a 6 y el proyecto industrial van paso a paso, con todas las capturas: construyen las bases. El proyecto final es un enunciado corto a propósito: con esas bases, tu equipo diseña la solución, conecta el gemelo y hace la práctica completa por su cuenta.

## Evaluación

| Componente | Porcentaje |
| --- | --- |
| Parciales (2) | 36 % |
| Tareas y quices | 14 % |
| Proyecto Final (Mecanismo controlado) | 25 % |
| Proyecto Control Industrial de Movimiento | 25 % |

Tomado del programa de la asignatura v2026-2S. Entregas: documento del proyecto académico en la **semana 11**; documento del proyecto industrial el **15 de diciembre**. Las sustentaciones de los proyectos son extraclase y se concertan con cada equipo.

## Programa calendario 2026-2S

| Semana | Jueves | Viernes |
| --- | --- | --- |
| 1 | 27 ago · Presentación del curso. Mecanismo y servomecanismo. Arquitectura de un sistema de control de movimiento. Presentación de proyectos | 28 ago · Cinemática y dinámica. Cadenas cinemáticas, movilidad y fórmula de Grübler |
| 2 | 3 sep · Transmisión de potencia mecánica. Transformadores mecánicos | 4 sep · Reductores de velocidad y cargas reflejadas |
| 3 | 10 sep · Casos de estudio y ecuaciones generalizadas de movimiento | 11 sep · Dinámica aplicada de mecanismos y análisis de carga |
| 4 | 17 sep · Celebración de los 25 años de Ingeniería Mecatrónica | 18 sep · Celebración de los 25 años de Ingeniería Mecatrónica |
| 5 | 24 sep · Generación de trayectorias: posición, velocidad y aceleración | 25 sep · Selección de servomotores: relación de inercia, torque y velocidad dinámicos |
| 6 | 1 oct · Módulo 2. Clasificación de motores eléctricos. Motor DC | 2 oct · Motores AC síncronos y asíncronos, brushless y paso a paso |
| 7 | 8 oct · Modelado electromecánico del motor DC | 9 oct · Integración motor–transmisión–mecanismo. Función de transferencia |
| 8 | 15 oct · Estimación experimental de parámetros. Simulación y validación | 16 oct · **Parcial 1** |
| 9 | 22 oct · Módulo 3. Desempeño. Lazo cerrado. Control de posición, velocidad y torque | 23 oct · Control PID: diseño, sintonía y criterios de desempeño |
| 10 | 29 oct · Aspectos computacionales de implementación del controlador | 30 oct · Control feedforward y seguimiento de trayectorias |
| 11 · **entrega del proyecto académico** | 5 nov · Control de posición y trayectoria. Error de seguimiento | 6 nov · Simulación, implementación y validación experimental del servomecanismo |
| 12 | 12 nov · Control industrial 1/4: PLC/PAC, servodrive, motor, encoder y ejes. Grafcet | 13 nov · Control industrial 2/4: de Grafcet a Ladder para la formadora de cajas |
| 13 | 19 nov · Control industrial 3/4: laboratorio Studio 5000; ejes e instrucciones de movimiento | 20 nov · Control industrial 4/4: integración controlador–gemelo digital; puesta en marcha virtual |
| 14 | 26 nov · Módulo 4. SCR, TRIAC, BJT, MOSFET e IGBT | 27 nov · Conversión y conmutación aplicada. PWM y puente H |
| 15 | 3 dic · Accionamiento de motores DC con PWM. Conversión DC-DC | 4 dic · Accionamiento de motores AC. Variadores de frecuencia y drivers |
| 16 | 10 dic · Integración electrónica de potencia–motor–drive–servomecanismo | 11 dic · **Parcial 2** |
| Cierre | 15 dic · **Entrega del documento del proyecto industrial** | 16 dic · Cierre de clases |

## Conocimientos previos

Fundamentos de mecanismos, electrónica análoga y digital, programación y control automático. Estudiantes de otros programas con estas bases son bienvenidos.

## Convivencia y comunicación

Las novedades, documentos y asignaciones se publican en **Google Classroom** y se comunican al correo institucional. Se espera una actuación íntegra y responsable en el uso de referentes académicos y de herramientas de inteligencia artificial en documentos, análisis y diseños del curso.

## Material de apoyo

- [Referencias, bibliografía y correspondencia con el material original](recursos/referencias.md)
- [Glosario](recursos/glosario.md)
