# Guía 6 · Secuencia de la etiquetadora: lógica por pasos con tres ejes

[← Guía 5](../guia-5-instrucciones-de-movimiento/README.md) · [Índice de guías](../README.md) · Siguiente: [Proyecto final →](../../03-proyecto-final/README.md)

*Basada en la Guía 6, Aspectos de programación de movimiento III de III (junio de 2015). Contiene todas las figuras de la guía original, en el orden del procedimiento.* Etapa 3 · Aplicación coordinada.

## Objetivos

Al terminar esta guía podrás:

1. Usar las instrucciones de comparación (EQU, GEQ, LEQ) y de movimiento de datos (MOV).
2. Declarar nuevas variables para simular y controlar el comportamiento del sistema.
3. Programar una lógica por pasos (etapas) en Ladder a partir de un Grafcet.
4. Usar los bits `.IP` y `.PC` de las instrucciones de movimiento como transiciones.
5. Coordinar los tres ejes de la etiquetadora: banda en jog, X engranado a la banda e Y con movimiento a posición.

## Para qué te sirve

| En los proyectos del curso | En tu vida profesional |
| --- | --- |
| Es la base del programa del [proyecto final](../../03-proyecto-final/README.md): allí la conectas al gemelo digital y la llevas a la máquina completa por tu cuenta. El mismo patrón de pasos es el que completas en la formadora del [proyecto industrial](../../02-proyecto-industrial/03-programa-base-y-grafcet.md). | Casi toda máquina automática es una secuencia: llenar, tapar, etiquetar, paletizar. El patrón "variable de paso + comparación + transición" funciona en cualquier PLC y se traduce directamente a Grafcet (IEC 60848), a SFC o a un `CASE` en texto estructurado. Quien lo domina puede leer y modificar programas de máquinas que no escribió. |

## 1. La aplicación

Una estación aplica pegante "al vuelo" sobre la solapa de cajas que avanzan por una banda transportadora:

<p align="center"><img src="img/f01-etiquetadora-de-cajas.jpg" alt="Etiquetadora de cajas: banda (eje rotacional), sensor de caja, eje lineal que sigue a la caja y cabezal de pegante de dos boquillas (Rockwell Automation, Studio 5000 Level 5)" width="640"></p>
<p align="center"><sub><b>Figura 1.</b> Etiquetadora de cajas: banda (eje rotacional), sensor de caja, eje lineal que sigue a la caja y cabezal de pegante de dos boquillas (Rockwell Automation, Studio 5000 Level 5)</sub></p>

- **Banda (eje rotacional, maestro):** mueve las cajas a velocidad constante.
- **Sensor de caja:** detecta cuándo una caja llega a un punto de la banda.
- **Eje X (esclavo):** al detectar la caja se engrana a la banda, así el cabezal viaja con la caja.
- **Eje Y:** al mismo tiempo cruza la solapa de la caja hasta 55 cm. Como la caja no ocupa todo el recorrido de Y, el pegante se aplica solo entre 10 y 50 cm.
- Al final, X e Y vuelven a 0 y esperan la caja siguiente.

### Un ciclo, en una gráfica

<p align="center"><img src="img/ciclo-etiquetadora.png" alt="Simulación de un ciclo: velocidades de la banda y de X, posiciones de la caja, X e Y, y la salida Aplicar_Pegante por pasos" width="85%"></p>

Lee la gráfica de arriba hacia abajo (la numeración de pasos es la de la sección 4):

- **Paso 4:** X acelera con el embrague hasta la velocidad de la banda y desde ahí la sigue. Mientras acelera queda atrás de la caja una distancia $v_b^2 / 2a_c$ (aquí, 1 cm). Y recorre 0 → 55 cm con perfil trapezoidal.
- `Aplicar_Pegante` se activa solo mientras Y está entre 10 y 50 cm.
- **Paso 5:** se detiene el engranaje de X. **Paso 6:** X e Y vuelven a 0. La caja sigue su camino.
- **Paso 3:** la máquina espera la caja siguiente. Si la siguiente caja llega antes de que termine el paso 6, se pierde: ese es el límite de ritmo de la máquina.

## 2. Marco teórico

### 2.1 Instrucciones de comparación y de movimiento de datos

**EQU** (*Equal*, grupo *Compare*): compara *Source A* con *Source B*; si el rung es verdadero y son iguales, su salida es verdadera. Debajo de *Source A* se ve el valor actual de la variable (en la figura, `??` porque aún no tiene valor).

<p align="center"><img src="img/f02-instruccion-equ.png" alt="Instrucción EQU" width="240"></p>
<p align="center"><sub><b>Figura 2.</b> Instrucción EQU</sub></p>

**MOV** (*Move*, grupo *Move/Logic*): escribe el valor de *Source* en *Dest*. Se usa al final del rung para pasar a la etapa siguiente.

<p align="center"><img src="img/f03-instruccion-mov.png" alt="Instrucción MOV" width="240"></p>
<p align="center"><sub><b>Figura 3.</b> Instrucción MOV</sub></p>

**GEQ** (*Greater Than or Equal*, grupo *Compare*): verdadera si A ≥ B. Sirve, por ejemplo, para comparar la posición de un eje con un valor.

<p align="center"><img src="img/f04-instruccion-geq.png" alt="Instrucción GEQ" width="230"></p>
<p align="center"><sub><b>Figura 4.</b> Instrucción GEQ</sub></p>

**LEQ** (*Less Than or Equal*, grupo *Compare*): verdadera si A ≤ B.

<p align="center"><img src="img/f05-instruccion-leq.png" alt="Instrucción LEQ" width="230"></p>
<p align="center"><sub><b>Figura 5.</b> Instrucción LEQ</sub></p>

> [!TIP]
> En Logix, las comparaciones se ponen **en serie** como condiciones del rung, igual que un contacto. Encadenar GEQ y LEQ en serie es un "Y" lógico: el rung es verdadero solo dentro de la ventana. Logix también tiene **LIM** (*Limit Test*), que hace lo mismo en un solo bloque.

### 2.2 Bits de estado como transiciones

Cada bloque de movimiento tiene salidas que se comportan como variables booleanas:

<p align="center"><img src="img/f06-salidas-de-bloque.png" alt="Salidas del bloque MAS: EN, DN, ER, IP y PC" width="380"></p>
<p align="center"><sub><b>Figura 6.</b> Salidas del bloque MAS: EN, DN, ER, IP y PC</sub></p>

- `.IP` (*In Process*): el movimiento está en curso. Sirve como transición para movimientos **indefinidos** (un jog nunca "termina").
- `.PC` (*Process Complete*): el movimiento terminó. Sirve como transición para movimientos **finitos** (home, movimiento a posición, parada).

Se leen con un *Examine On* y el nombre del tag seguido del bit: por ejemplo, `eje_Rotacional.MAS[0].PC` se activa cuando ese MAS terminó.

> [!WARNING]
> **El bit `.PC` no se borra cuando el rung se vuelve falso.** Se borra solo cuando la instrucción se vuelve a ejecutar, en la siguiente transición de falso a verdadero de su rung. Si usas un `.PC` como transición en un paso donde **no** se ejecutó la instrucción, puede estar verdadero desde el ciclo anterior y saltar el paso. Regla práctica: la instrucción y la transición que lee su `.PC` van en el **mismo paso**, y la instrucción se ejecuta al entrar a ese paso.

## 3. Materiales

- PAC 1769-L30ERM y computador con Studio 5000.

  <p align="center"><img src="img/f07-segmento-del-controlador-1769-l30rm.png" alt="Controlador 1769-L30ERM" width="320"></p>
  <p align="center"><sub><b>Figura 7.</b> Controlador 1769-L30ERM</sub></p>

  <p align="center"><img src="img/f08-software-studio-5000.jpg" alt="Studio 5000" width="320"></p>
  <p align="center"><sub><b>Figura 8.</b> Studio 5000</sub></p>

- Por cada eje: servomotor, cable de potencia, cable de realimentación, filtro de línea, cable Ethernet y drive Kinetix 350.

<table>
  <tr>
    <td align="center">

<p align="center"><img src="img/f09-servomotor-mpl-a230p-hj72aa.jpg" alt="Servomotor MPL-A230P-HJ72AA" width="130"></p>
<p align="center"><sub><b>Figura 9.</b> Servomotor MPL-A230P-HJ72AA</sub></p>

</td>
    <td align="center">

<p align="center"><img src="img/f10-cable-de-potencia.jpg" alt="Cable de potencia" width="150"></p>
<p align="center"><sub><b>Figura 10.</b> Cable de potencia</sub></p>

</td>
    <td align="center">

<p align="center"><img src="img/f11-cable-para-conexion-del-encoder.png" alt="Cable de realimentación (encoder)" width="170"></p>
<p align="center"><sub><b>Figura 11.</b> Cable de realimentación (encoder)</sub></p>

</td>
    <td align="center">

<p align="center"><img src="img/f15-driver-2097-v31pr2-lm.jpg" alt="Drive Kinetix 350 2097-V31PR2-LM" width="110"></p>
<p align="center"><sub><b>Figura 15.</b> Drive Kinetix 350 2097-V31PR2-LM</sub></p>

</td>
  </tr>
  <tr>
    <td align="center">

<p align="center"><img src="img/f12-pagina-6.jpg" alt="Filtro de línea" width="200"></p>
<p align="center"><sub><b>Figura 12.</b> Filtro de línea</sub></p>

</td>
    <td align="center">

<p align="center"><img src="img/f13-filtro-de-linea-industrial-con-entrada.jpg" alt="Filtro de línea con clavija industrial de tres patas" width="200"></p>
<p align="center"><sub><b>Figura 13.</b> Filtro de línea con clavija industrial de tres patas</sub></p>

</td>
    <td align="center" colspan="2">

<p align="center"><img src="img/f14-cable-ethernet.jpg" alt="Cable Ethernet" width="180"></p>
<p align="center"><sub><b>Figura 14.</b> Cable Ethernet</sub></p>

</td>
  </tr>
</table>

- Botonera de la estación y un sensor réflex que simula la detección de la caja.

## 4. La secuencia

```mermaid
stateDiagram-v2
    direction TB
    P0: Paso 0 · Espera
    P1: Paso 1 · Home de los tres ejes (MAH)
    P2: Paso 2 · Banda en marcha (MAJ)
    P3: Paso 3 · Espera de caja
    P4: Paso 4 · X engranado a la banda (MAG) y Y hacia 55 cm (MAM)
    P5: Paso 5 · Detener engranaje de X y movimiento de Y (MAS)
    P6: Paso 6 · X e Y regresan a 0 (MAM)
    [*] --> P0
    P0 --> P1: Inicio_Operacion
    P1 --> P2: los tres MAH completos (.PC)
    P2 --> P3: MAJ de la banda en proceso (.IP)
    P3 --> P4: Sensor_Caja
    P4 --> P5: MAM de Y completo (.PC)
    P5 --> P6: los dos MAS completos (.PC)
    P6 --> P3: los dos MAM completos (.PC)
```

> [!NOTE]
> **Corrección a la guía de 2015.** La guía de 2015 usaba seis pasos (0 a 5): en su paso 3 esperaba el sensor, lanzaba MAG y MAM **y** leía `MAM.PC` para pasar al paso siguiente, todo en el mismo rung. Desde el segundo ciclo, al volver al paso 3, el `.PC` del MAM del ciclo anterior sigue verdadero y la máquina avanza sin esperar la caja. Por eso aquí la espera (paso 3) y el movimiento (paso 4) son pasos distintos. Las figuras de 2015 conservan su numeración original; cada una indica a qué paso de esta guía corresponde.

| Paso en esta guía | Paso en 2015 | Qué hace |
| --- | --- | --- |
| 0 | 0 | Espera `Inicio_Operacion` |
| 1 | 1 | Home de los tres ejes |
| 2 | 2 | Banda en jog |
| 3 | 3 (primera parte) | Espera `Sensor_Caja` |
| 4 | 3 (segunda parte) | MAG de X, MAM de Y a 55 cm, ventana de pegante |
| 5 | 4 | MAS de X (*Gear*) y de Y (*Move*) |
| 6 | 5 | MAM de X e Y a 0 |

## 5. Procedimiento

Parte del proyecto de la [guía 5](../guia-5-instrucciones-de-movimiento/README.md). Conserva los rungs de paradas y habilitación de la [guía 4](../guia-4-lenguajes-tags-y-estados-del-eje/README.md) (MGSD, MGS, MGSR, MAFR, MASR, MSO, MSF) y los MAS de cada eje. Borra los demás rungs de prueba de la guía 5.

### 5.1 Variables

Crea tres variables nuevas:

- `Inicio_Operacion`: entrada física que inicia la rutina una vez los servos están activos. Alias: `Local:4:I.Data.1`.
- `Sensor_Caja`: entrada física que indica que una caja pasa por cierto punto de la banda. Alias: `Local:4:I.Data.4`.
- `Aplicar_Pegante`: salida física que muestra cuándo el sistema aplica pegante. Alias: `Local:5:O.Data.2`.

<p align="center"><img src="img/f16-variables-del-programa.jpg" alt="Variables del programa de la etiquetadora" width="760"></p>
<p align="center"><sub><b>Figura 16.</b> Variables del programa de la etiquetadora</sub></p>

Revisa el mapa completo de entradas y salidas, porque algunas cambian de bit respecto a la guía 4:

| Tag | Alias | Función |
| --- | --- | --- |
| `Servo_On` | `Local:4:I.Data.0` | Habilitar los servos (MSO) |
| `Inicio_Operacion` | `Local:4:I.Data.1` | Iniciar la rutina de etiquetado |
| `Parada_Emergencia` | `Local:4:I.Data.2` | Parada por programa del grupo (MGS / MGSD) |
| `Servo_Off` | `Local:4:I.Data.3` | Deshabilitar los servos (MAS / MSF) |
| `Sensor_Caja` | `Local:4:I.Data.4` | Detección de caja; inicia el movimiento de X e Y |
| `Testigo` | `Local:5:O.Data.0` | Piloto: servos habilitados |
| `Testigo_Parada` | `Local:5:O.Data.1` | Piloto: servos deshabilitados o parada activa |
| `Aplicar_Pegante` | `Local:5:O.Data.2` | Piloto: ventana de aplicación de pegante |

> [!CAUTION]
> `Parada_Emergencia` es una **parada por programa**, no una función de seguridad. La parada de emergencia de la estación es el hongo cableado y el STO de los drives. Revisa [seguridad y reglas](../../03-proyecto-final/01-seguridad-y-reglas.md) antes de energizar.

### 5.2 Instrucciones repetidas: arreglos en el tipo de dato

En esta secuencia el mismo eje usa dos veces el mismo tipo de instrucción: Y tiene un MAM de ida y uno de regreso; X tiene un MAS para la parada general y otro para detener el engranaje. Cada bloque necesita su propio tag, así que esos miembros deben ser **arreglos**.

1. Abre **Data Types → User-Defined → Bloque_Instrucciones** y cambia el tipo de `MAS` y `MAM` de `MOTION_INSTRUCTION` a **`MOTION_INSTRUCTION[2]`**:

   <p align="center"><img src="img/f17-bloque-de-instrucciones-definido-por-el.jpg" alt="Bloque_Instrucciones con MAS y MAM como arreglos MOTION_INSTRUCTION[2]" width="700"></p>
   <p align="center"><sub><b>Figura 17.</b> Bloque_Instrucciones con MAS y MAM como arreglos MOTION_INSTRUCTION[2]</sub></p>

   > [!NOTE]
   > **Corrección a la guía de 2015.** La guía decía que `MOTION_INSTRUCTION[2]` "crea 3 etiquetas". Crea **2**: los índices `[0]` y `[1]`.

2. Actualiza los MAS que ya tienes: por ejemplo, en el eje X, `eje_X.MAS` pasa a ser `eje_X.MAS[0]`. Haz lo mismo en cada eje.

   <p align="center"><img src="img/f18-modificacion-de-bloque-mas.png" alt="Rung de los MAS con los tags actualizados" width="700"></p>
   <p align="center"><sub><b>Figura 18.</b> Rung de los MAS con los tags actualizados</sub></p>

   <p align="center"><img src="img/f19-enfasis-bloque-mas.jpg" alt="Detalle de los MAS con índice [0]" width="300"></p>
   <p align="center"><sub><b>Figura 19.</b> Detalle de los MAS con índice [0]</sub></p>

Asignación de índices:

| Tag (2015) | Uso |
| --- | --- |
| `eje_Rotacional.MAS[0]`, `eje_X.MAS[0]`, `eje_Y.MAS[0]` | Paradas de la guía 5 (`Servo_Off`) |
| `eje_X.MAS[1]` | Detener el engranaje de X (paso 5) |
| `eje_Y.MAS[1]` | Detener el movimiento de Y (paso 5) |
| `eje_Y.MAM[0]` | Y hacia 55 cm (paso 4) |
| `eje_X.MAM[1]`, `eje_Y.MAM[1]` | Regreso a 0 (paso 6) |
| `eje_Rotacional.MAG` | Engranaje X ← banda (paso 4) |

### 5.3 La variable de paso

Cada paso es un rung con esta forma:

```text
|--[EQU Paso n]--+--[acciones del paso n]-----------------------------|
|                |                                                    |
|                +--[transición]-----------------[MOV n+1 → step]-----|
```

El EQU "abre" el rung solo en su paso; las acciones se ejecutan al entrar y el MOV, en paralelo, cambia de paso cuando se cumple la transición.

### 5.4 Paso 0 → 1: inicio

1. Después de los rungs de los MAS, agrega un rung con un *Examine On* de `Inicio_Operacion`:

   <p align="center"><img src="img/f20-boton-de-inicio-de-operacion.png" alt="Examine On de Inicio_Operacion" width="700"></p>
   <p align="center"><sub><b>Figura 20.</b> Examine On de Inicio_Operacion</sub></p>

2. Antes del contacto, agrega un **EQU** (pestaña *Compare*):

   <p align="center"><img src="img/f21-bloque-equ.png" alt="EQU antes de Inicio_Operacion" width="700"></p>
   <p align="center"><sub><b>Figura 21.</b> EQU antes de Inicio_Operacion</sub></p>

3. En *Source A* escribe `step` (la variable de paso); clic derecho sobre el nombre → **New "step"**:

   <p align="center"><img src="img/f22-creacion-de-variable-step.png" alt="Menú New 'step' sobre Source A" width="320"></p>
   <p align="center"><sub><b>Figura 22.</b> Menú New "step" sobre Source A</sub></p>

4. En *New Tag*, tipo **DINT**, y **Create**:

   <p align="center"><img src="img/f23-creacion-de-la-variable.png" alt="Creación de la variable step" width="320"></p>
   <p align="center"><sub><b>Figura 23.</b> Creación de la variable step</sub></p>

5. *Source B* = 0. Al final del rung agrega un **MOV** (pestaña *Move/Logic*):

   <p align="center"><img src="img/f24-bloque-mov-de-move-logic.png" alt="Instrucción MOV en la pestaña Move/Logic" width="640"></p>
   <p align="center"><sub><b>Figura 24.</b> Instrucción MOV en la pestaña Move/Logic</sub></p>

6. MOV con *Source* = 1 y *Dest* = `step`: al pulsar `Inicio_Operacion` la secuencia pasa al paso 1.

   <p align="center"><img src="img/f25-configuracion-del-bloque-mov.png" alt="Rung del paso 0 completo" width="700"></p>
   <p align="center"><sub><b>Figura 25.</b> Rung del paso 0 completo</sub></p>

Agrega en serie la condición de que los tres ejes estén habilitados (por ejemplo, los `.PC` de los MSO o el estado del eje), para no arrancar la secuencia con los servos apagados.

### 5.5 Paso 1: home de los tres ejes

1. Rung con **EQU** `step` = 1 y, en ramas paralelas, un **MAH** para cada eje (el home por defecto es la posición 0):

   <p align="center"><img src="img/f26-rutina-de-home.png" alt="Rung del paso 1: EQU y tres MAH" width="700"></p>
   <p align="center"><sub><b>Figura 26.</b> Rung del paso 1: EQU y tres MAH</sub></p>

2. En otra rama, un **MOV** a 2:

   <p align="center"><img src="img/f27-configuracion-bloque-mov-a-paso-2.png" alt="MOV al paso 2 en paralelo con los MAH" width="300"></p>
   <p align="center"><sub><b>Figura 27.</b> MOV al paso 2 en paralelo con los MAH</sub></p>

3. Antes del MOV, tres *Examine On* con el `.PC` del MAH de cada eje (para el eje rotacional, `eje_Rotacional.MAH.PC`):

   <p align="center"><img src="img/f28-pagina-14.png" alt="Contactos .PC de los MAH antes del MOV" width="320"></p>
   <p align="center"><sub><b>Figura 28.</b> Contactos .PC de los MAH antes del MOV</sub></p>

   <p align="center"><img src="img/f29-configuracion-mediante-process-complete.png" alt="Transición del paso 1: los tres MAH completos" width="560"></p>
   <p align="center"><sub><b>Figura 29.</b> Transición del paso 1: los tres MAH completos</sub></p>

Así la secuencia avanza solo cuando los tres ejes llegaron a home. Con *Homing* *Active/Immediate* (guía 5), el home de cada eje es la posición actual: antes de pulsar `Inicio_Operacion`, lleva X e Y a su posición de reposo.

### 5.6 Paso 2: la banda en marcha

1. Rung con **EQU** `step` = 2 y un **MAJ** sobre el eje rotacional:

   <p align="center"><img src="img/f30-inicio-de-movimiento-en-el-eje.png" alt="Rung del paso 2: EQU y MAJ del eje rotacional" width="760"></p>
   <p align="center"><sub><b>Figura 30.</b> Rung del paso 2: EQU y MAJ del eje rotacional</sub></p>

2. Configuración del MAJ:

   <p align="center"><img src="img/f31-configuracion-maj.jpg" alt="MAJ de la banda configurado" width="260"></p>
   <p align="center"><sub><b>Figura 31.</b> MAJ de la banda configurado</sub></p>

   | Operando | Valor 2015 |
   | --- | --- |
   | Direction | 0 (positiva) |
   | Speed / Units | 15 / *% of Maximum* |
   | Accel, Decel / Units | 10 / *% of Maximum* |
   | Profile | *Trapezoidal* |
   | Accel Jerk, Decel Jerk / Units | 100 / *% of Time* |
   | Merge / Merge Speed | *Disabled* / *Programmed* |

   > [!NOTE]
   > **Corrección a la guía de 2015.** La guía ponía *jerk* 100 % del tiempo "para suavizar el perfil trapezoidal". Con perfil trapezoidal el jerk se ignora (guía 5). Si quieres suavizar el arranque de la banda, usa *S-curve*.

3. El jog es indefinido: no termina nunca, por eso la transición usa `.IP`. En paralelo, `[XIC eje_Rotacional.MAJ.IP] [MOV 3 → step]`:

   <p align="center"><img src="img/f32-habilitacion-de-bloque-mov-mediante-ip.png" alt="Transición del paso 2 con el bit IP del MAJ" width="760"></p>
   <p align="center"><sub><b>Figura 32.</b> Transición del paso 2 con el bit IP del MAJ</sub></p>

### 5.7 Paso 3: espera de caja

`[EQU step 3] [XIC Sensor_Caja] [MOV 4 → step]`

En la máquina, un sensor réflex simula la detección de la caja. En el proyecto final la caja la detecta el sensor del gemelo digital.

### 5.8 Paso 4: X sigue a la caja, Y cruza la solapa

En 2015 este paso estaba dentro del rung del paso 3, después del contacto `Sensor_Caja`:

<p align="center"><img src="img/f33-engranaje-electronico-entre-eje-rotacional-y.png" alt="Rung de 2015 con EQU 3, Sensor_Caja y MAG (en esta guía: paso 4, sin el contacto del sensor)" width="760"></p>
<p align="center"><sub><b>Figura 33.</b> Rung de 2015 con EQU 3, Sensor_Caja y MAG (en esta guía: paso 4, sin el contacto del sensor)</sub></p>

Rung `[EQU step 4]` con estas ramas en paralelo:

1. **MAG**: esclavo X, maestro el eje rotacional (banda).

   <p align="center"><img src="img/f34-configuracion-de-bloque-mag.png" alt="MAG de 2015: esclavo eje X, maestro eje rotacional, relación 2" width="320"></p>
   <p align="center"><sub><b>Figura 34.</b> MAG de 2015: esclavo eje X, maestro eje rotacional, relación 2</sub></p>

   | Operando | Valor 2015 | Comentario |
   | --- | --- | --- |
   | Slave Axis / Master Axis | `GPSS_eje_X` / `GPSS_eje_Rotacional` | |
   | Motion Control | `eje_Rotacional.MAG` | |
   | Direction | 0 | El esclavo va en el mismo sentido que el maestro |
   | Ratio | 2 | Ver la corrección |
   | Slave Counts / Master Counts | `sc` / `mc` | Tags creados en 2015; con *Ratio Format* = *Real* no se usan |
   | Master Reference | *Actual* | |
   | Ratio Format | *Real* | |
   | Clutch | *Enabled* | |
   | Accel Rate / Units | 50 / *% of Maximum* | Aceleración del embrague |

   > [!NOTE]
   > **Corrección a la guía de 2015.** La guía usaba *Ratio* = 2 para que el cabezal "se desplace a la misma velocidad de la caja". Si la banda y X están escalados en cm de recorrido lineal (guía 3), la relación correcta es **1**: con 2, el cabezal va al doble de la velocidad de la caja y se le adelanta. Con otras unidades, la relación es la que iguala la velocidad lineal del cabezal con la de la banda.

2. **MAM** absoluto sobre Y con `eje_Y.MAM[0]`, hasta 55 cm (el recorrido de Y es 60 cm; 55 deja margen frente al límite):

   <p align="center"><img src="img/f35-bloque-mam-eje-y.png" alt="MAM de Y en paralelo con el MAG" width="760"></p>
   <p align="center"><sub><b>Figura 35.</b> MAM de Y en paralelo con el MAG</sub></p>

   <p align="center"><img src="img/f36-configuracion-del-bloque-mam.png" alt="MAM de Y a 55 cm configurado" width="280"></p>
   <p align="center"><sub><b>Figura 36.</b> MAM de Y a 55 cm configurado</sub></p>

   | Operando | Valor 2015 |
   | --- | --- |
   | Move Type | 0 (absoluto) |
   | Position | 55 (cm) |
   | Speed / Units | 15 / *% of Maximum* |
   | Accel, Decel / Units | 15 / *% of Maximum* |
   | Profile | *Trapezoidal* |
   | Accel Jerk, Decel Jerk | 0 |
   | Merge / Merge Speed | *Disabled* / *Programmed* |

3. **Ventana de pegante.** El pegante solo se aplica entre 10 y 50 cm de Y. Agrega una rama con **GEQ** (límite inferior, *Source A* = `GPSS_eje_Y.ActualPosition`, *Source B* = 10) y **LEQ** (límite superior, *Source A* = `GPSS_eje_Y.ActualPosition`, *Source B* = 50) en serie:

   <p align="center"><img src="img/f37-limites-de-aplicacion-de-pegante.jpg" alt="Ventana de pegante con GEQ y LEQ" width="480"></p>
   <p align="center"><sub><b>Figura 37.</b> Ventana de pegante con GEQ y LEQ</sub></p>

   Al final de esa rama, un *Output Energize* con `Aplicar_Pegante`. El piloto se enciende cuando Y está dentro de la ventana:

   <p align="center"><img src="img/f38-aplicar-pegante.png" alt="Salida Aplicar_Pegante después de GEQ y LEQ" width="560"></p>
   <p align="center"><sub><b>Figura 38.</b> Salida Aplicar_Pegante después de GEQ y LEQ</sub></p>

4. **Transición:** en otra rama, `[XIC eje_Y.MAM[0].PC] [MOV 5 → step]`: cuando Y llega a 55 cm, pasa al paso siguiente.

   <p align="center"><img src="img/f39-fin-de-desplazamiento-de-eje-y.jpg" alt="Transición con el PC del MAM de Y (en 2015, MOV 4)" width="640"></p>
   <p align="center"><sub><b>Figura 39.</b> Transición con el PC del MAM de Y (en 2015, MOV 4)</sub></p>

> [!TIP]
> El OTE de `Aplicar_Pegante` está dentro del rung del paso 4: fuera de ese paso la salida queda en 0 aunque Y pase por la ventana al regresar. Es exactamente lo que se quiere: no aplicar pegante en el regreso.

### 5.9 Paso 5: detener el engranaje

Antes de regresar los ejes hay que detener sus movimientos: en X el engranaje (*Gear*) con la banda; en Y el movimiento (*Move*).

1. Rung nuevo con EQU, dos MAS en ramas paralelas y un MOV:

   <p align="center"><img src="img/f40-elementos-a-ingresar-en-el-nuevo.png" alt="Elementos del rung del paso 5 (en 2015, paso 4)" width="760"></p>
   <p align="center"><sub><b>Figura 40.</b> Elementos del rung del paso 5 (en 2015, paso 4)</sub></p>

2. **EQU**: *Source A* = `step`, *Source B* = 5 (en 2015, 4):

   <p align="center"><img src="img/f41-comparador-equ.png" alt="EQU del paso 5 (en 2015, 4)" width="280"></p>
   <p align="center"><sub><b>Figura 41.</b> EQU del paso 5 (en 2015, 4)</sub></p>

3. **MAS de X**: tag `eje_X.MAS[1]`, *Stop Type* **Gear**, *Change Decel* **Yes**, *Decel Rate* 15 % del máximo, *Change Decel Jerk* No, *Decel Jerk* 0.

   <p align="center"><img src="img/f42-configuracion-bloque-mas-para-el-eje.png" alt="MAS del eje X con Stop Type Gear" width="320"></p>
   <p align="center"><sub><b>Figura 42.</b> MAS del eje X con Stop Type Gear</sub></p>

4. **MAS de Y**: tag `eje_Y.MAS[1]`, *Stop Type* **Move**, *Change Decel* **Yes**, *Decel Rate* 15 % del máximo. En 2015 se puso *Decel Jerk* 15 "para detenerlo más suave"; con perfil trapezoidal no tiene efecto.

   <p align="center"><img src="img/f43-configuracion-bloque-mas-para-el-eje.png" alt="MAS del eje Y con Stop Type Move" width="300"></p>
   <p align="center"><sub><b>Figura 43.</b> MAS del eje Y con Stop Type Move</sub></p>

5. **Transición**: `[XIC eje_X.MAS[1].PC] [XIC eje_Y.MAS[1].PC] [MOV 6 → step]` (en 2015, MOV 5):

   <p align="center"><img src="img/f44-bloque-mov-para-saltar-al-paso.png" alt="Transición del paso 5 con los PC de los dos MAS" width="480"></p>
   <p align="center"><sub><b>Figura 44.</b> Transición del paso 5 con los PC de los dos MAS</sub></p>

El MAS de X es el que importa: sin él, X seguiría engranado a la banda indefinidamente. Y ya terminó su movimiento; su MAS es una protección por si la transición llegara por otro camino.

### 5.10 Paso 6: regreso a 0

1. Rung nuevo con EQU (`step` = 6; en 2015, 5), dos MAM en paralelo y, en otra rama, dos *Examine On* en serie con un MOV:

   <p align="center"><img src="img/f45-elementos-a-ingresar-en-el-nuevo.png" alt="Elementos del rung del paso 6 (en 2015, paso 5)" width="700"></p>
   <p align="center"><sub><b>Figura 45.</b> Elementos del rung del paso 6 (en 2015, paso 5)</sub></p>

2. **MAM de X**: tag `eje_X.MAM[1]`, absoluto, posición 0, velocidad, aceleración y desaceleración 15 % del máximo, trapezoidal, jerk 0:

   <p align="center"><img src="img/f46-configuracion-bloque-mam-para-el-eje.png" alt="MAM de regreso del eje X" width="250"></p>
   <p align="center"><sub><b>Figura 46.</b> MAM de regreso del eje X</sub></p>

3. **MAM de Y**: igual, con `eje_Y.MAM[1]`:

   <p align="center"><img src="img/f47-configuracion-bloque-mam-para-el-eje.png" alt="MAM de regreso del eje Y" width="280"></p>
   <p align="center"><sub><b>Figura 47.</b> MAM de regreso del eje Y</sub></p>

4. **Transición**: `[XIC eje_X.MAM[1].PC] [XIC eje_Y.MAM[1].PC] [MOV 3 → step]`: cuando los dos ejes llegan a 0, la secuencia vuelve a esperar caja.

   <p align="center"><img src="img/f48-bloque-mov-para-saltar-al-paso.png" alt="Transición del paso 6: MOV 3 a step" width="460"></p>
   <p align="center"><sub><b>Figura 48.</b> Transición del paso 6: MOV 3 a step</sub></p>

### 5.11 Límites de recorrido

La guía de 2015 observó que, al regresar a 0, la posición real quedaba con un pequeño valor negativo y el eje entraba en falla por *soft limit*. La solución fue cambiar *Maximum Negative* de 0 a −1 cm en **Axis Properties → Scaling** de Y y de X:

<p align="center"><img src="img/f49-cambio-soft-travel-limits-para-el.jpg" alt="Soft travel limits del eje Y con Maximum Negative en −1" width="700"></p>
<p align="center"><sub><b>Figura 49.</b> Soft travel limits del eje Y con Maximum Negative en −1</sub></p>

<p align="center"><img src="img/f50-cambio-soft-travel-limits-para-el.jpg" alt="Soft travel limits del eje X con Maximum Negative en −1" width="640"></p>
<p align="center"><sub><b>Figura 50.</b> Soft travel limits del eje X con Maximum Negative en −1</sub></p>

> [!NOTE]
> **Corrección a la guía de 2015.** No es un parche: es diseño. Un servo real siempre tiene **error de seguimiento** (guía 5) y un pequeño sobrepaso al llegar, así que un límite de software exactamente en la posición de trabajo se dispara tarde o temprano. Los *soft limits* deben quedar **fuera** del rango de trabajo, con un margen mayor que el error máximo que midas, y **dentro** del recorrido mecánico (guía 3). Si la llegada a 0 se pasa más de lo esperado, revisa la sintonía en lugar de ampliar el límite.

### 5.12 Prueba

1. Descarga el programa y pasa el controlador a *Remote Run*.
2. `Servo_On`: los tres ejes se habilitan y enciende `Testigo`.
3. `Inicio_Operacion`: home de los tres ejes y la banda arranca a velocidad constante.
4. Activa `Sensor_Caja`: X sigue a la banda, Y avanza hacia 55 cm y `Aplicar_Pegante` enciende solo entre 10 y 50 cm.
5. Al llegar Y a 55 cm, X se detiene y los dos regresan a 0. La secuencia vuelve al paso 3.
6. Repite el paso 4 **al menos tres veces**: así compruebas que la secuencia no se salta la espera desde el segundo ciclo.
7. `Servo_Off` detiene y deshabilita; `Parada_Emergencia` detiene el grupo.

Sigue el valor de `step` en *Controller Tags* o en los EQU, y la posición de Y en los GEQ y LEQ. Arma una tendencia con `step`, la velocidad de la banda y de X, la posición de Y y `Aplicar_Pegante`, y compárala con la [gráfica del ciclo](#un-ciclo-en-una-gráfica).

## 6. Experimentos

1. **Transición equivocada:** en el paso 2 cambia `.IP` por `.PC`. ¿Qué pasa y por qué?
2. **El bit que no se borra:** monta temporalmente la versión de 2015 (espera, MAG, MAM y transición en el mismo paso) y corre dos ciclos. Explica con los bits `.PC` lo que observas.
3. **Relación de engranaje:** prueba *Ratio* 1 y 2. Mide cuánto se adelanta el cabezal respecto a la caja en cada caso.
4. **Ritmo máximo:** activa `Sensor_Caja` cada vez más seguido. ¿Desde qué intervalo entre cajas se pierde una? Calcúlalo con los tiempos de los pasos 4, 5 y 6 y compáralo con lo medido.
5. **Transferencia:** escribe la misma secuencia en texto estructurado con `CASE step OF` o como SFC.

## Resultados esperados

Una aplicación de tres ejes que corre en ciclo continuo con una secuencia por pasos, comparaciones para controlar salidas y todas las instrucciones de movimiento de las guías 4 y 5.

## Verificación

- [ ] El mapa de E/S coincide con el cableado de la estación y los pilotos responden.
- [ ] Ningún tag de instrucción se usa en dos bloques.
- [ ] La secuencia completa al menos tres ciclos seguidos sin saltarse la espera de caja.
- [ ] `Aplicar_Pegante` se enciende solo entre 10 y 50 cm de Y y no en el regreso.
- [ ] El cabezal viaja a la velocidad de la caja (relación de engranaje justificada).
- [ ] Los *soft limits* de X e Y tienen margen y ningún ciclo produce falla.

## Preguntas

1. ¿Por qué la transición del paso 2 usa `.IP` y la del paso 4 usa `.PC`?
2. ¿Qué pasa si la caja siguiente llega cuando la secuencia está en el paso 6? ¿Cómo lo detectarías y qué harías en una máquina real?
3. Si `Parada_Emergencia` detiene el grupo en el paso 4, ¿en qué paso queda la secuencia? ¿Cómo diseñarías la recuperación?
4. La posición en la que se aplica el pegante sobre la caja depende del error de seguimiento de X. ¿Cuánto vale con los servos reales y cómo lo reducirías?

## Referencias

- Rockwell Automation. *Studio 5000 Logix Designer Level 5: Advanced Motion Programming*, 2013 (origen de la aplicación de la etiquetadora).
- Rockwell Automation. *Logix 5000 Controllers General Instructions* (1756-RM003): EQU, GEQ, LEQ, LIM, MOV.
- Rockwell Automation. [Motion Axis Move (MAM)](https://www.rockwellautomation.com/en-us/docs/studio-5000-logix-designer/38-01/contents-ditamap/instruction-set/instructions/motion-axis-move--mam-.html): comportamiento de los bits `.IP` y `.PC`.
- PLCopen. *IEC 61131-3* ([plcopen.org](https://plcopen.org/iec-61131-3)).
- IEC 60848:2013. *GRAFCET specification language for sequential function charts*.
- Grisales, V. H. *Autómatas programables*, presentación del curso, Universidad Nacional de Colombia, 2014.
