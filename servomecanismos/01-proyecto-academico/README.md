# 01 · Proyecto académico: mecanismo controlado

[← Servomecanismos](../README.md) · Siguiente: [Proyecto industrial →](../02-proyecto-industrial/README.md)

El proyecto académico integra los componentes básicos de un servomecanismo: un mecanismo, un motor que lo mueve, un modelo del conjunto y un controlador que lo hace seguir una trayectoria, validado con simulación y experimentación. Es la base conceptual de los proyectos industrial y final: allí el lazo de control lo cierra un servodrive industrial, pero las preguntas son las mismas.

> [!NOTE]
> El enunciado, el alcance y la rúbrica del proyecto académico se publican en **Google Classroom**. Esta página organiza el trabajo según los módulos del curso; no reemplaza el enunciado.

**Entrega del documento:** semana 11 del calendario. **Sustentación:** extraclase, concertada con el equipo.

## Ruta de trabajo

El proyecto recorre los módulos 1 a 3 del curso:

```mermaid
flowchart LR
    M1["Módulo 1<br/>Mecanismo y trayectoria<br/>cinemática, dinámica,<br/>carga reflejada"] --> S["Selección del motor<br/>relación de inercia,<br/>torque y velocidad"]
    S --> M2["Módulo 2<br/>Modelo del actuador<br/>motor DC, función de<br/>transferencia, parámetros"]
    M2 --> M3["Módulo 3<br/>Control<br/>PID, feedforward,<br/>sintonía"]
    M3 --> V["Validación<br/>simulación y<br/>experimento"]
    V -. "error de seguimiento<br/>fuera de lo esperado" .-> M3
```

| Etapa | Pregunta que responde | Resultado de aprendizaje |
| --- | --- | --- |
| Mecanismo y trayectoria | ¿Qué movimiento debe hacer la carga y qué torque y velocidad exige? | RA2 |
| Selección del motor | ¿Qué motor y qué transmisión cumplen el ciclo con margen? | RA2 |
| Modelo del actuador | ¿Cómo responde el motor con su carga? ¿Cuáles son sus parámetros reales? | RA3 |
| Control | ¿Qué controlador sigue la trayectoria con el error aceptable? | RA4 |
| Validación | ¿Coinciden simulación y experimento? ¿Por qué no, cuando no coinciden? | RA3 y RA4 |

## Relaciones que vas a usar

Inercia de la carga reflejada al motor a través de una transmisión de relación $N$ (vueltas del motor por vuelta de la carga):

$$J_{ref} = \frac{J_{carga}}{N^2}$$

Relación de inercias, uno de los criterios de selección del servomotor:

$$\frac{J_{ref}}{J_{motor}}$$

Modelo del motor DC de imán permanente, con resistencia $R$, inductancia $L$, constante de torque $K_t$, constante de fuerza contraelectromotriz $K_e$, inercia total $J$ y fricción viscosa $b$:

$$\frac{\Omega(s)}{V(s)} = \frac{K_t}{(Js + b)(Ls + R) + K_t K_e}$$

Las ecuaciones completas, sus supuestos y su uso se ven en clase; cítalas desde la bibliografía del curso en el informe.

## Cómo conecta con los proyectos siguientes

| Lo que haces aquí | Dónde reaparece |
| --- | --- |
| Generar una trayectoria de posición, velocidad y aceleración | Perfiles trapezoidales de la [formadora de cajas](../02-proyecto-industrial/02-perfiles-trapezoidales.md) |
| Sintonizar un lazo de posición y velocidad | *Autotune* de los ejes Kinetix en la [guía 3](../guias-pac-y-servomecanismos/guia-3-escalado-y-puesta-en-marcha/README.md) |
| Feedforward para reducir el error de seguimiento | Ganancias de feedforward del drive y engranaje electrónico en la [guía 5](../guias-pac-y-servomecanismos/guia-5-instrucciones-de-movimiento/README.md) |
| Escalar el movimiento del motor a la carga | Escalado de ejes en la [guía 3](../guias-pac-y-servomecanismos/guia-3-escalado-y-puesta-en-marcha/README.md) |

## Bibliografía de apoyo

Ver [referencias del curso](../recursos/referencias.md#bibliografía-del-curso), en particular Norton (mecanismos), Hughes y Drury, y Crowder (motores), Kirckof (selección de servomotores), Ellis y Gurocak (control de movimiento).
