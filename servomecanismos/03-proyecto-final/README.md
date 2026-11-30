# 03 · Proyecto final: etiquetadora de cajas con PAC físico, tres servomotores y gemelo digital

[← Servomecanismos](../README.md) · Anterior: [Proyecto industrial](../02-proyecto-industrial/README.md)

En el proyecto industrial completaste un programa que alguien más empezó, en un controlador emulado. Aquí **lo haces todo tu equipo**: programas desde cero el PAC CompactLogix del laboratorio y tres servomotores reales, y conectas el gemelo digital de la máquina al mismo PAC.

Esta página es deliberadamente corta. No hay un paso a paso: tienes las bases (la [instalación y uso del software](../guias-pac-y-servomecanismos/00-instalacion-software/README.md), la [formadora del proyecto industrial](../02-proyecto-industrial/README.md) y las [guías 0 a 6 de PAC y servomecanismos](../guias-pac-y-servomecanismos/README.md)) y con ellas construyes la solución.

## La máquina

<p align="center"><img src="img/etiquetadora-vista-superior.png" alt="Vista superior de la etiquetadora: banda transportadora, sensor de caja, eje X que sigue a la caja y eje Y que cruza la solapa con el cabezal" width="75%"></p>

Una estación aplica pegante "al vuelo" sobre la solapa de cajas que avanzan por una banda:

1. La banda (eje rotacional) avanza a velocidad constante.
2. Un sensor detecta la caja.
3. El eje X sigue a la caja a su misma velocidad.
4. Mientras tanto, el eje Y cruza la solapa con el cabezal; el pegante se aplica solo en una parte de su recorrido.
5. X e Y vuelven a su posición inicial y esperan la caja siguiente.

## El reto

Tu equipo debe entregar una estación que cumpla estos requisitos:

| # | Requisito |
| --- | --- |
| R1 | El PAC de tu tablero, programado por el equipo desde un proyecto nuevo, controla los **tres servomotores reales** con sus drives Kinetix 350. |
| R2 | La estación ejecuta el ciclo de la etiquetadora de forma continua, caja tras caja, sin saltarse pasos. |
| R3 | El **gemelo digital** de la etiquetadora está conectado al PAC y **refleja** lo que hacen los servos reales. |
| R4 | Desde el gemelo se puede **mover un eje a una velocidad** y el servo real correspondiente se mueve. |
| R5 | La caja que detecta el gemelo puede iniciar el ciclo de la máquina real. |
| R6 | La estación se detiene de forma segura y predecible en cualquier momento, y se recupera de fallas. |

Cómo lo logras es decisión del equipo, y debes poder justificar cada decisión.

## Reglas que no se negocian

> [!WARNING]
> - **Seguridad primero.** Ningún servo se energiza sin la [lista de chequeo de seguridad](01-seguridad-y-reglas.md) completa y revisada por el monitor.
> - **El PAC es la única autoridad sobre los motores.** El gemelo puede pedir y mostrar; las decisiones (habilitar, limitar, detener) las toma el programa del PAC.
> - **Nunca se cierra un lazo de control a través de OPC.** OPC DA no es determinista; los lazos de posición y velocidad los cierran los drives y el PAC.
> - **Velocidad baja primero.** Toda prueba nueva arranca a baja velocidad.

## Lo que ya sabes y dónde lo aprendiste

| Para… | Lo aprendiste en |
| --- | --- |
| Crear el proyecto, declarar E/S y comunicarte con tu PAC | [Guía 1](../guias-pac-y-servomecanismos/guia-1-proyecto-y-modulos-io/README.md) |
| Declarar drives, grupo de movimiento y ejes | [Guía 2](../guias-pac-y-servomecanismos/guia-2-drives-y-ejes/README.md) |
| Escalar, limitar, probar y sintonizar cada eje | [Guía 3](../guias-pac-y-servomecanismos/guia-3-escalado-y-puesta-en-marcha/README.md) |
| Habilitar, detener y recuperar los ejes | [Guía 4](../guias-pac-y-servomecanismos/guia-4-lenguajes-tags-y-estados-del-eje/README.md) |
| Mover ejes: jog, posición, home, engranaje | [Guía 5](../guias-pac-y-servomecanismos/guia-5-instrucciones-de-movimiento/README.md) |
| Programar la secuencia por pasos de la etiquetadora | [Guía 6](../guias-pac-y-servomecanismos/guia-6-secuencia-de-la-etiquetadora/README.md) |
| Probar un programa en un controlador emulado | [Instalación, guía 02](../guias-pac-y-servomecanismos/00-instalacion-software/02-studio5000-emulate-rslinx.md) |
| Publicar tags por OPC DA y conectarlos a un gemelo en NX MCD | [Instalación, guía 03](../guias-pac-y-servomecanismos/00-instalacion-software/03-opc-da-y-nx-mcd.md) y [proyecto industrial](../02-proyecto-industrial/05-corrida-con-el-gemelo.md) |
| Validar el movimiento con tendencias | [Proyecto industrial, guía 6](../02-proyecto-industrial/06-validacion-y-optimizacion.md) |

## Preguntas que tu equipo tendrá que responder

No tienen una única respuesta correcta; responderlas es parte del proyecto.

1. ¿Qué tags necesita leer el gemelo y cuáles necesita escribir? ¿Quién es dueño de cada uno?
2. En la formadora, RSLinx llegaba a un controlador emulado. ¿Qué cambia para llegar al PAC de tu tablero, y qué no cambia?
3. Si el gemelo pide mover un eje a una velocidad, ¿qué debe verificar el PAC antes de obedecer? ¿Qué pasa si la comunicación con el gemelo se cae a mitad del movimiento?
4. ¿Cómo garantizas que el gemelo y el servo real se mueven hacia el mismo lado y en las mismas unidades?
5. ¿Cuánto se atrasa el gemelo respecto al servo real? ¿Cómo lo mides?
6. ¿Cómo pruebas tu programa sin arriesgar los motores antes de ir al laboratorio?

## Una forma de avanzar

El mismo programa puede recorrer tres modos de trabajo. No es obligatorio, pero ahorra tiempo de laboratorio:

| Modo | Controlador | Ejes | Para qué |
| --- | --- | --- | --- |
| A | Logix Emulate en tu computador | Virtuales | Escribir y depurar la lógica y la conexión con el gemelo |
| B | PAC del laboratorio | Virtuales | Probar en el hardware real sin energizar motores |
| C | PAC del laboratorio | Servos reales | Puesta en marcha y validación final |

## Entregables

> [!NOTE]
> La forma en que el proyecto final se integra a la nota la define el docente. Esta es la evidencia mínima.

- **Arquitectura y decisiones:** diagrama de la solución (PAC, drives, RSLinx, gemelo) y la justificación de cada decisión de diseño.
- **Especificación:** Grafcet de la secuencia, mapa de E/S y tabla de las señales que intercambian el PAC y el gemelo (nombre, tipo, sentido, unidades).
- **Programa:** el proyecto de Studio 5000 (`.ACD`) o las rutinas exportadas (`.L5X`).
- **Puesta en marcha:** escalado justificado, pruebas de conexión, polaridad y sintonía de cada eje.
- **Evidencia funcional:** video con el gemelo y los servos reales moviéndose a la vez, cumpliendo R2 a R5; tendencias del ciclo; retardo medido entre el servo y el gemelo.
- **Seguridad:** listas de chequeo de cada sesión y la prueba de que R6 se cumple.

## Estado del material

> [!NOTE]
> - **Gemelo de la etiquetadora:** el modelo en NX MCD lo entrega el curso. Confirma con el monitor la versión disponible y su ubicación.
> - **Versiones:** confirma con el monitor la versión de Studio 5000 de los computadores del laboratorio y el firmware de los PAC. Un proyecto solo se descarga a un controlador con la misma revisión mayor.
