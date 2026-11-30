# 3 · Programa base y Grafcet

[← Perfiles trapezoidales](02-perfiles-trapezoidales.md) · Siguiente: [Completar Formado y Home →](04-completar-formado-y-home.md)

**Al terminar:** puedes explicar qué hace cada rutina del programa base, cómo se entra y se sale de cada etapa, y dónde va tu código.

## Grafcet de la máquina

El programa está escrito en Ladder, pero organizado como un Grafcet: **etapas** (estados en los que se ejecutan acciones) y **transiciones** (condiciones que habilitan la etapa siguiente). Cada bloque del diagrama corresponde a una rutina de `MainProgram`.

<p align="center">
  <img src="img/grafcet-formadora.jpg" alt="Diagrama de operación de la formadora: Process Setup (E0, E1), Main Condition, Forming (E2, E3), Homing (E4), Reset Process (E5) y la rutina paralela NX Signals" width="85%">
</p>
<p align="center"><sub>Flechas verdes: secuencia normal. Rojas: esperas hasta que una tarea termina. Azul: lazo principal que reinicia el ciclo. Fuente: Guía de Box Forming, 2023.</sub></p>

La misma secuencia, en forma de máquina de estados:

```mermaid
stateDiagram-v2
    direction TB
    [*] --> E0
    E0: E0 · Alistar servos
    E1: E1 · Banda en marcha
    MC: Condición principal
    E2: E2 · Formado Y y Z
    E3: E3 · Formado X (Y continúa)
    E4: E4 · Home
    E5: E5 · Reset de variables
    E0 --> E1: C0 servos habilitados
    E1 --> MC: C1 banda encendida
    MC --> E2: caja detectada y Y = 0
    E2 --> E3: C2 Z completo
    E3 --> E4: C3 X, Y, Z completos y frenados
    E4 --> E5: C4 home completo y frenado
    E5 --> MC: C5 variables reiniciadas, ejes quietos
```

## Rutinas

| Rutina | Etapas | Qué hace | ¿La modificas? |
| --- | --- | --- | --- |
| `Main` | — | Llama las subrutinas. En su **rung 4** está la condición principal: C1 habilita el primer ciclo y C5 los siguientes | No |
| Process Setup | E0, E1 | Parada de emergencia, reinicio de motores, alistamiento de los servos (E0) y arranque de la banda (E1) | No |
| **`B_Process_Formado`** | E2, E3 | E2 mueve Y y Z; cuando Z termina (C2), E3 mueve X mientras Y sigue. Al terminar los tres ejes se ejecuta el frenado (MAS) y se cumple C3 | **Sí: la programas tú** |
| **`C_Process_Home`** | E4 | Lleva los tres ejes al origen; al terminar y frenar se cumple C4 | **Sí: completas instrucciones y parámetros** |
| Process Reset | E5 | Reinicia las variables del ciclo con bobinas de desenclavamiento (*unlatch*) y atiende `STOP_ALL`. Al terminar se cumple C5 | No |
| `NX_Signals` | Paralela | Corre siempre. Copia el estado de los ejes a tags propios para OPC (`Eje_X_Posicion_Actual`, etc.) y genera la aparición de cajas con un temporizador en el **rung 4** | Solo el preset del temporizador |

### Cómo se ve cada rutina

El programa usa, además de contactos y bobinas, instrucciones para llamar subrutinas y para detectar flancos:

<p align="center"><img src="img/simbolos-ladder-del-programa-base.png" alt="JSR, RET, ONS, bobina de enclavamiento L y de desenclavamiento U" width="560"></p>
<p align="center"><sub>Instrucciones del programa base: JSR (saltar a subrutina), RET (retornar de subrutina), ONS (contacto de un solo disparo), OTL (enclavar) y OTU (desenclavar). Fuente: Guía de Box Forming, 2023.</sub></p>

**`Main`**: llama las subrutinas y, en el rung 4, habilita el ciclo con C1 o C5.

<p align="center"><img src="img/main-program-ladder.png" alt="Rutina Main en Ladder" width="760"></p>
<p align="center"><sub>Rutina Main del programa base.</sub></p>

**Process Setup** (E0, E1): parada, reinicio, alistamiento de servos y arranque de la banda.

<p align="center"><img src="img/process-setup-ladder.png" alt="Rutina Process Setup en Ladder" width="640"></p>
<p align="center"><sub>Rutina Process Setup.</sub></p>

**`C_Process_Home`** (E4): este es el esquema básico que debes completar. Los puntos verticales indican que el patrón se repite para los demás ejes.

<p align="center"><img src="img/process-home-diagrama-basico.png" alt="Esquema básico de la rutina C_Process_Home con MAM y MAS indexados" width="700"></p>
<p align="center"><sub>Esquema básico de C_Process_Home: MAM de cada eje con índice [1], MAS y la condición de fin de etapa.</sub></p>

**Process Reset** (E5): desenclava los bits del ciclo.

<p align="center"><img src="img/process-reset-ladder.png" alt="Rutina Process Reset en Ladder" width="640"></p>
<p align="center"><sub>Rutina Process Reset.</sub></p>

**`NX_Signals`** (paralela): copia los datos de los ejes a los tags que lee el gemelo y genera la aparición de cajas. *SEÑAL NX – OUTPUT* es el sensor de la máquina: NX la escribe en el controlador cuando la caja está en posición.

<p align="center"><img src="img/nx-signals-ladder.png" alt="Rutina NX_Signals en Ladder" width="640"></p>
<p align="center"><sub>Rutina NX_Signals.</sub></p>

En su **rung 4** está el temporizador que fija cada cuánto aparece una caja en el gemelo (preset en milisegundos; se ajusta en la [guía 5](05-corrida-con-el-gemelo.md)):

<p align="center"><img src="img/nx-signals-temporizador-rung-4.png" alt="Temporizador del rung 4 de NX_Signals" width="760"></p>
<p align="center"><sub>Temporizador de aparición de cajas en NX_Signals. Fuente: Recomendaciones Proyecto Industrial v25-2S.</sub></p>

### Por qué el gemelo no lee directamente los ejes

`NX_Signals` copia posiciones y velocidades a tags intermedios y el gemelo solo ve esos tags. Así, la interfaz con el gemelo queda separada de la lógica de movimiento: puedes cambiar la lógica sin romper el mapeo de señales, y el gemelo nunca escribe sobre una variable de los ejes.

### Bobinas MAS como condición de cambio de etapa

`Eje_X.MAS`, `Eje_Y.MAS` y `Eje_Z.MAS` actúan como condiciones: la etapa avanza (C3 en Formado, C4 en Home) cuando los ejes terminaron su movimiento **y** completaron el frenado.

### Indexación de las instrucciones de movimiento

Cada instrucción de movimiento necesita su propio tag `MOTION_INSTRUCTION`. El programa base usa **arreglos** para que la misma instrucción pueda aparecer en varias rutinas sin compartir tag:

<p align="center"><img src="img/indexacion-mam-en-arreglos.png" alt="Bloque MAM del eje Y con el tag Eje_Y.MAM[0]" width="760"></p>
<p align="center"><sub>Indexación del MAM del eje Y en B_Process_Formado. Fuente: Recomendaciones Proyecto Industrial v25-2S.</sub></p>

| Rutina | MAM del eje Y |
| --- | --- |
| `B_Process_Formado` (primer uso) | `Eje_Y.MAM[0]` |
| `C_Process_Home` (segundo uso) | `Eje_Y.MAM[1]` |
| Una rutina adicional | `Eje_Y.MAM[2]`, y así sucesivamente |

La misma regla aplica a las demás instrucciones (MAS, MAJ…). Revisa en *Data Types → User-Defined* cómo está declarada la estructura de cada eje en el programa base y qué miembros son arreglos.

> [!WARNING]
> Nunca uses el mismo tag de instrucción en dos bloques. Si dos MAM comparten `Eje_Y.MAM[0]`, sus bits de estado (`.EN`, `.IP`, `.PC`, `.ER`) se pisan y la secuencia avanza o se bloquea sin razón aparente. Si necesitas más índices de los que tiene el arreglo, amplía su dimensión en el tipo de dato.

## Antes de programar: analiza

Respondan en equipo y guarden las respuestas para el informe:

1. ¿Qué bits representan cada etapa (E0 … E5) y cada condición (C0 … C5) en el programa? Ubíquenlos en las rutinas.
2. En el rung 4 de `Main`, ¿por qué hay dos caminos (C1 y C5) para habilitar el ciclo?
3. ¿Qué pasa con las etapas activas cuando se activa `STOP_ALL`? ¿Qué rung lo garantiza?
4. ¿Cómo se asegura Process Reset de que solo una etapa esté activa a la vez?
5. ¿Qué tags escribe `NX_Signals` y cuáles lee el gemelo?
6. ¿Qué eje se controla en velocidad y cuáles en posición? ¿Qué instrucción mueve cada uno?

**Siguiente:** [Completar Formado y Home →](04-completar-formado-y-home.md)
