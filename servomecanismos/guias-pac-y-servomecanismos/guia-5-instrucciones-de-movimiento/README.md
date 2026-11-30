# Guía 5 · Instrucciones de movimiento: MAS, MAH, MAJ, MAM y MAG

[← Guía 4](../guia-4-lenguajes-tags-y-estados-del-eje/README.md) · [Índice de guías](../README.md) · Siguiente: [Guía 6 · Secuencia de la etiquetadora →](../guia-6-secuencia-de-la-etiquetadora/README.md)

*Basada en la Guía 5, Aspectos de programación de movimiento II de III (junio de 2015). Contiene todas las figuras de la guía original, en el orden del procedimiento.* Etapa 2 · Programación de movimiento.

## Objetivos

Al terminar esta guía podrás:

1. Organizar los tags de instrucción de cada eje en un tipo de dato definido por el usuario.
2. Programar y parametrizar home (MAH), jog (MAJ), movimiento a posición (MAM) y parada (MAS).
3. Engranar electrónicamente dos ejes (MAG).
4. Leer en una tendencia la diferencia entre un perfil trapezoidal y uno en curva S, y medir el error de seguimiento.

## Para qué te sirve

| En los proyectos del curso | En tu vida profesional |
| --- | --- |
| MAM y MAS son las instrucciones que completas en la formadora del [proyecto industrial](../../02-proyecto-industrial/04-completar-formado-y-home.md). MAJ, MAH y MAG, junto con MAM y MAS, son todas las que necesita la etiquetadora del [proyecto final](../../03-proyecto-final/README.md). | Estas cinco instrucciones existen en todas las plataformas de control de movimiento. El estándar **PLCopen Motion Control** las define con nombres comunes: si sabes usar MAM en Studio 5000, sabes usar `MC_MoveAbsolute` en TIA Portal de Siemens o en EcoStruxure de Schneider Electric. |

### Equivalencias con PLCopen Motion Control

| Logix (Rockwell) | PLCopen | Función |
| --- | --- | --- |
| MSO / MSF | `MC_Power` | Habilitar y deshabilitar el eje |
| MAH | `MC_Home` | Referenciar el eje |
| MAJ | `MC_MoveVelocity` | Mover a velocidad constante |
| MAM (absoluto / incremental) | `MC_MoveAbsolute` / `MC_MoveRelative` | Mover a una posición |
| MAS | `MC_Stop` / `MC_Halt` | Detener el movimiento |
| MAG | `MC_GearIn` / `MC_GearOut` | Engranaje electrónico |
| MAFR | `MC_Reset` | Reiniciar fallas |

## 1. Marco teórico: instrucciones de movimiento

Con las paradas de la [guía 4](../guia-4-lenguajes-tags-y-estados-del-eje/README.md) funcionando, esta guía agrega las instrucciones que mueven los ejes. Están en la pestaña *Motion Move* de Studio 5000.

### 1.1 MAS · Motion Axis Stop

Inicia una parada controlada de un tipo de movimiento del eje y borra sus bits de estado. Si el eje está quieto, no tiene efecto.

<p align="center"><img src="img/f01-bloque-funcional-mas.png" alt="Bloque MAS" width="300"></p>
<p align="center"><sub><b>Figura 1.</b> Bloque MAS</sub></p>

- *Axis* y *Motion Control*: el eje y su tag `MOTION_INSTRUCTION`.
- *Stop Type*: qué movimiento se detiene. **0** todos, **1** *Jog*, **2** *Move*, **3** *Gear*. Un eje puede tener varios movimientos a la vez.
- *Change Decel*: si se usa una desaceleración distinta de la configurada.

> [!NOTE]
> **Corrección a la guía de 2015.** La guía decía que, con *Change Decel* = *No*, "el motor se detendrá en el momento". En realidad MAS usa entonces la **desaceleración máxima configurada en el eje**: no es una parada instantánea. Mídelo en la tendencia.

### 1.2 MAH · Motion Axis Home

Lleva el eje a su referencia (*home*) con la secuencia definida en **Axis Properties → Homing**.

<p align="center"><img src="img/f02-bloque-funcional-mah.png" alt="Bloque MAH" width="300"></p>
<p align="center"><sub><b>Figura 2.</b> Bloque MAH</sub></p>

### 1.3 MAJ · Motion Axis Jog

Mueve el eje a velocidad constante, alcanzada con una rampa. El movimiento es **indefinido**: lo detiene un MAS tipo *Jog* (o un MSF). *Direction*: **0** adelante, **1** atrás. La velocidad se da en unidades/s o en % del máximo.

<p align="center"><img src="img/f03-bloque-funcional-maj.jpg" alt="Bloque MAJ" width="280"></p>
<p align="center"><sub><b>Figura 3.</b> Bloque MAJ</sub></p>

### 1.4 MAM · Motion Axis Move

Mueve el eje a una posición con un perfil en rampa. *Move Type*: **0** absoluto (a la posición indicada), **1** incremental (esa distancia desde la posición actual).

<p align="center"><img src="img/f04-bloque-funcional-mam.png" alt="Bloque MAM" width="260"></p>
<p align="center"><sub><b>Figura 4.</b> Bloque MAM</sub></p>

MAM tiene la opción ***Merge***: con *Merge* deshabilitado, cada MAM espera a que el eje se detenga; con *Merge* habilitado, el nuevo movimiento reemplaza al anterior sin detener el eje.

<p align="center"><img src="img/f05-opcion-merge.png" alt="Dos MAM seguidos con Merge habilitado (arriba) y deshabilitado (abajo)" width="420"></p>
<p align="center"><sub><b>Figura 5.</b> Dos MAM seguidos con Merge habilitado (arriba) y deshabilitado (abajo)</sub></p>

#### Perfiles de movimiento: trapezoidal y curva S

<p align="center"><img src="img/trapezoidal-vs-curva-s.png" alt="Comparación de velocidad y aceleración entre un perfil trapezoidal y uno en curva S para el mismo recorrido" width="85%"></p>

- **Trapezoidal:** aceleración constante, crucero y desaceleración constante. Es el más rápido para unos límites de velocidad y aceleración dados, pero la aceleración salta de golpe: el *jerk* (derivada de la aceleración) es, en teoría, infinito. Eso excita vibraciones en la mecánica.
- **Curva S:** limita el *jerk*, de modo que la aceleración cambia de forma gradual. Es más suave con la mecánica y con la carga, a cambio de más tiempo con los mismos límites.

> [!IMPORTANT]
> Con perfil **trapezoidal**, Logix **ignora** los operandos de *jerk* (*Accel Jerk*, *Decel Jerk*), aunque el bloque exige llenarlos. Solo se usan con perfil **S-curve**. Con *Jerk Units* = *% of Time*, el jerk se expresa como el porcentaje del tiempo de aceleración que se dedica a suavizar: con 100 %, toda la rampa es una curva S, como en la figura.

### 1.5 Engranaje electrónico

El engranaje electrónico simula un acople mecánico entre dos ejes que **no están acoplados mecánicamente**: el esclavo sigue la posición del maestro multiplicada por una relación.

<p align="center"><img src="img/f06-engranaje-electronico.png" alt="Engranaje electrónico: la posición del maestro, por la relación maestro:esclavo, da la consigna de posición del esclavo" width="520"></p>
<p align="center"><sub><b>Figura 6.</b> Engranaje electrónico: la posición del maestro, por la relación maestro:esclavo, da la consigna de posición del esclavo</sub></p>

La relación se cambia por programa, sin cambiar piñones, y el acople se puede activar y desactivar con la máquina en marcha. Es la base del seguimiento "al vuelo" de la etiquetadora.

### 1.6 MAG · Motion Axis Gear

Habilita el engranaje electrónico entre un eje esclavo y un maestro.

<p align="center"><img src="img/f07-bloque-funcional-mag.png" alt="Bloque MAG" width="280"></p>
<p align="center"><sub><b>Figura 7.</b> Bloque MAG</sub></p>

- *Direction* del esclavo respecto al maestro: **0** mismo sentido, **1** opuesto, **2** invierte el sentido actual, **3** mantiene el actual.
- *Ratio*: relación de engranaje entre esclavo y maestro.

Bits de estado de un tag `MOTION_INSTRUCTION`:

| Bit | Significado |
| --- | --- |
| `.EN` | El rung habilitó la instrucción |
| `.DN` | La instrucción se aceptó y se inició |
| `.IP` | El movimiento está en proceso |
| `.PC` | El proceso se completó (el eje llegó o se detuvo) |
| `.ER` | Error; el código está en `.ERR` |

> [!TIP]
> Las instrucciones de movimiento se ejecutan en el **flanco de subida** del rung. Para repetir un movimiento, el rung debe volver a falso y luego a verdadero. Para cambiar la velocidad de un jog en curso, vuelve a ejecutar el MAJ con la nueva velocidad.

## 2. Materiales

- PAC 1769-L30ERM y computador con Studio 5000.

  <p align="center"><img src="img/f08-segmento-del-controlador-1769-l30rm.png" alt="Controlador 1769-L30ERM" width="320"></p>
  <p align="center"><sub><b>Figura 8.</b> Controlador 1769-L30ERM</sub></p>

  <p align="center"><img src="img/f09-software-studio-5000.jpg" alt="Studio 5000" width="320"></p>
  <p align="center"><sub><b>Figura 9.</b> Studio 5000</sub></p>

- Por cada eje: servomotor, cable de potencia, cable de realimentación, filtro de línea, cable Ethernet y drive Kinetix 350.

<table>
  <tr>
    <td align="center">

<p align="center"><img src="img/f10-servomotor-mpl-a230p-hj72aa.jpg" alt="Servomotor MPL-A230P-HJ72AA" width="130"></p>
<p align="center"><sub><b>Figura 10.</b> Servomotor MPL-A230P-HJ72AA</sub></p>

</td>
    <td align="center">

<p align="center"><img src="img/f11-cable-de-potencia.jpg" alt="Cable de potencia" width="150"></p>
<p align="center"><sub><b>Figura 11.</b> Cable de potencia</sub></p>

</td>
    <td align="center">

<p align="center"><img src="img/f12-cable-para-conexion-del-encoder.png" alt="Cable de realimentación (encoder)" width="170"></p>
<p align="center"><sub><b>Figura 12.</b> Cable de realimentación (encoder)</sub></p>

</td>
  </tr>
  <tr>
    <td align="center">

<p align="center"><img src="img/f13-pagina-10.jpg" alt="Filtro de línea" width="200"></p>
<p align="center"><sub><b>Figura 13.</b> Filtro de línea</sub></p>

</td>
    <td align="center">

<p align="center"><img src="img/f14-cable-ethernet.jpg" alt="Cable Ethernet" width="180"></p>
<p align="center"><sub><b>Figura 14.</b> Cable Ethernet</sub></p>

</td>
    <td align="center">

<p align="center"><img src="img/f15-driver-2097-v31pr2-lm.jpg" alt="Drive Kinetix 350 2097-V31PR2-LM" width="110"></p>
<p align="center"><sub><b>Figura 15.</b> Drive Kinetix 350 2097-V31PR2-LM</sub></p>

</td>
  </tr>
</table>

## 3. Procedimiento

### 3.1 Un tipo de dato para los tags de instrucción

Cada bloque necesita su tag `MOTION_INSTRUCTION`; crearlos uno por uno es largo y confuso. Studio 5000 permite crear estructuras propias (*User-Defined Data Types*, UDT) que agrupan los tags de todas las instrucciones de un eje.

1. En el árbol, **Data Types**, clic derecho sobre **User-Defined → New Data Type**:

   <p align="center"><img src="img/f16-tipo-de-dato-definido-por-el.jpg" alt="New Data Type sobre User-Defined" width="320"></p>
   <p align="center"><sub><b>Figura 16.</b> New Data Type sobre User-Defined</sub></p>

2. Nombre del tipo: **`Bloque_Instrucciones`**. Recuérdalo: lo usarás al crear los tags.

   <p align="center"><img src="img/f17-bloque-instrucciones.png" alt="Nombre del tipo de dato Bloque_Instrucciones" width="760"></p>
   <p align="center"><sub><b>Figura 17.</b> Nombre del tipo de dato Bloque_Instrucciones</sub></p>

3. Agrega un miembro por instrucción: nombre, tipo `MOTION_INSTRUCTION` y una descripción.

   <p align="center"><img src="img/f18-nombre-de-la-etiqueta.png" alt="Nombre del primer miembro" width="700"></p>
   <p align="center"><sub><b>Figura 18.</b> Nombre del primer miembro</sub></p>

   <p align="center"><img src="img/f19-motion-instruction.png" alt="Tipo MOTION_INSTRUCTION del miembro" width="760"></p>
   <p align="center"><sub><b>Figura 19.</b> Tipo MOTION_INSTRUCTION del miembro</sub></p>

4. Incluye las instrucciones de la guía 4 (MGSD, MGS, MGSR, MAFR, MASR, MSO, MSF) y las de esta guía (MAS, MAH, MAJ, MAM, MAG). El tipo queda así:

   <p align="center"><img src="img/f20-bloque-de-instrucciones.jpg" alt="Tipo de dato Bloque_Instrucciones completo" width="760"></p>
   <p align="center"><sub><b>Figura 20.</b> Tipo de dato Bloque_Instrucciones completo</sub></p>

5. Abre **Tasks → MainTask → MainProgram → Program Tags**:

   <p align="center"><img src="img/f21-program-tags.png" alt="Program Tags en el árbol del proyecto" width="320"></p>
   <p align="center"><sub><b>Figura 21.</b> Program Tags en el árbol del proyecto</sub></p>

6. Crea un tag de tipo `Bloque_Instrucciones` para el grupo y para cada eje: `Drive`, `eje_rotacional`, `eje_x` y `eje_y` (2015). Con el **+** junto al nombre se despliegan sus miembros:

   <p align="center"><img src="img/f22-etiquetas-del-programa.png" alt="Tags del programa con los tags de tipo Bloque_Instrucciones" width="760"></p>
   <p align="center"><sub><b>Figura 22.</b> Tags del programa con los tags de tipo Bloque_Instrucciones</sub></p>

7. Cada tag trae un miembro por instrucción, con su propio nombre (`Drive.MGSD`, `eje_x.MSO`…). Así el programa queda ordenado:

   <p align="center"><img src="img/f23-estructura-de-datos.jpg" alt="Miembros del tag Drive" width="760"></p>
   <p align="center"><sub><b>Figura 23.</b> Miembros del tag Drive</sub></p>

> [!TIP]
> Para tres ejes con varios movimientos del mismo tipo, conviene que algunos miembros sean arreglos: la [guía 4](../guia-4-lenguajes-tags-y-estados-del-eje/README.md#69-resumen-del-programa) propone `UDT_Mov_Eje` con `MAM` y `MAS` de tipo `MOTION_INSTRUCTION[4]`. La [guía 6](../guia-6-secuencia-de-la-etiquetadora/README.md) usa arreglos.

### 3.2 Tags de prueba

Crea en *Program Tags* tres `BOOL` con acceso *Read/Write*: `Axis_Gear`, `Axis_Home` y `Axis_Profile`. Los accionarás con **Ctrl+T**.

<p align="center"><img src="img/f24-entradas-virtuales-declaradas-para-esta-guia.png" alt="Tags de prueba Axis_Gear, Axis_Home y Axis_Profile" width="760"></p>
<p align="center"><sub><b>Figura 24.</b> Tags de prueba Axis_Gear, Axis_Home y Axis_Profile</sub></p>

Se muestra cada bloque para el eje X; haz lo mismo con los otros ejes.

### 3.3 Home (MAH)

1. Rung nuevo con un *Examine On* de `Axis_Home`:

   <p align="center"><img src="img/f25-axis-home.jpg" alt="Examine On de Axis_Home" width="560"></p>
   <p align="center"><sub><b>Figura 25.</b> Examine On de Axis_Home</sub></p>

2. Agrega **MAH** (pestaña *Motion Move*). En *Axis* escoge el eje (en 2015, `GPSS_eje_x`) y en *Motion Control* el miembro `eje_x.MAH` del tag creado en 3.1:

   <p align="center"><img src="img/f26-seleccion-del-eje-sobre-el-que.jpg" alt="Selección del eje en el MAH" width="500"></p>
   <p align="center"><sub><b>Figura 26.</b> Selección del eje en el MAH</sub></p>

Los motores del laboratorio no tienen finales de carrera. En **Axis Properties → Homing** de cada eje usa *Mode* = *Active*, *Sequence* = *Immediate* y *Home Position* = 0: MAH toma la posición actual como origen, sin mover el eje. Antes de ejecutarlo, lleva el eje (y el gemelo) a la posición que quieres como cero.

### 3.4 Parada (MAS)

1. Rung nuevo con un *Examine On* de `Servo_Off` (el mismo pulsador físico del MSF) y el bloque **MAS**:

   <p align="center"><img src="img/f27-examine-on-relacionado-con-el-boton.png" alt="Examine On de Servo_Off y bloque MAS" width="760"></p>
   <p align="center"><sub><b>Figura 27.</b> Examine On de Servo_Off y bloque MAS</sub></p>

2. Escoge el eje y el tag `eje_x.MAS`:

   <p align="center"><img src="img/f28-seleccion-del-eje-sobre-el-que.png" alt="Selección del eje en el MAS" width="760"></p>
   <p align="center"><sub><b>Figura 28.</b> Selección del eje en el MAS</sub></p>

   <p align="center"><img src="img/f29-etiqueta-motion-instruction-asignada-para-el.jpg" alt="Tag MOTION_INSTRUCTION del MAS" width="760"></p>
   <p align="center"><sub><b>Figura 29.</b> Tag MOTION_INSTRUCTION del MAS</sub></p>

3. *Stop Type*: el tipo de movimiento que se detiene. En 2015 se escogió **Move** (el que hace MAM):

   <p align="center"><img src="img/f30-pagina-19.png" alt="Stop Type del MAS" width="760"></p>
   <p align="center"><sub><b>Figura 30.</b> Stop Type del MAS</sub></p>

4. *Change Decel*: en 2015 se escogió **No**. Recuerda la corrección de 1.1: con *No*, el eje desacelera con la desaceleración máxima configurada.

   <p align="center"><img src="img/f31-tasa-de-desaceleracion-seleccionada-para-el.png" alt="Change Decel del MAS" width="760"></p>
   <p align="center"><sub><b>Figura 31.</b> Change Decel del MAS</sub></p>

5. El rung queda así:

   <p align="center"><img src="img/f32-pagina-20.png" alt="Rung de Servo_Off con el MAS configurado" width="760"></p>
   <p align="center"><sub><b>Figura 32.</b> Rung de Servo_Off con el MAS configurado</sub></p>

### 3.5 Jog (MAJ)

MAJ mueve el eje a velocidad constante hasta que lo detiene un MAS tipo *Jog* o un MSF.

1. En 2015, el MAJ se puso en el rung de `Servo_On`, para habilitar el eje y arrancarlo con el mismo pulsador:

   <p align="center"><img src="img/f33-examine-on-asociado-al-boton-fisico.png" alt="Examine On de Servo_On para el MAJ" width="700"></p>
   <p align="center"><sub><b>Figura 33.</b> Examine On de Servo_On para el MAJ</sub></p>

   > [!WARNING]
   > **Corrección a la guía de 2015.** No uses el mismo pulsador para habilitar (MSO) y para mover (MAJ): el eje arrancaría en el mismo instante en que se energiza. Pon el MAJ en su propio rung, con un pulsador o tag distinto (por ejemplo `Axis_Jog` o `Inicio_Operacion`), y condiciona el movimiento a que el servo esté habilitado.

2. Agrega **MAJ** y escoge el eje y el tag `eje_x.MAJ`. *Direction* **0** (adelante), *Speed* **25** con *Speed Units* **% of Maximum**:

   <p align="center"><img src="img/f34-definicion-del-bloque-maj.png" alt="Definición del MAJ: eje, dirección y velocidad" width="760"></p>
   <p align="center"><sub><b>Figura 34.</b> Definición del MAJ: eje, dirección y velocidad</sub></p>

3. *Profile*: **Trapezoidal**:

   <p align="center"><img src="img/f35-seleccion-de-un-perfil-trapezoidal-para.png" alt="Perfil trapezoidal en el MAJ" width="640"></p>
   <p align="center"><sub><b>Figura 35.</b> Perfil trapezoidal en el MAJ</sub></p>

4. *Merge*: **Disabled** (no se combinan perfiles) y *Merge Speed*: **Programmed**:

   <p align="center"><img src="img/f36-opcion-merge-deshabilitada.png" alt="Merge deshabilitado en el MAJ" width="760"></p>
   <p align="center"><sub><b>Figura 36.</b> Merge deshabilitado en el MAJ</sub></p>

   <p align="center"><img src="img/f37-velocidad-de-merge-programada.png" alt="Merge Speed Programmed en el MAJ" width="760"></p>
   <p align="center"><sub><b>Figura 37.</b> Merge Speed Programmed en el MAJ</sub></p>

5. *Accel Rate* y *Decel Rate*: **10 % of Maximum**:

   <p align="center"><img src="img/f38-seleccion-de-tasa-y-unidades-de.png" alt="Aceleración y desaceleración del MAJ" width="760"></p>
   <p align="center"><sub><b>Figura 38.</b> Aceleración y desaceleración del MAJ</sub></p>

6. El MAJ queda configurado así:

   <p align="center"><img src="img/f39-bloque-funcional-maj-configurado.png" alt="MAJ configurado" width="260"></p>
   <p align="center"><sub><b>Figura 39.</b> MAJ configurado</sub></p>

| Operando | Valor 2015 | Comentario |
| --- | --- | --- |
| Direction | 0 | Adelante |
| Speed / Units | 25 / *% of Maximum* | Usa 10 % en la primera prueba con motores reales |
| Accel, Decel / Units | 10 / *% of Maximum* | |
| Profile | *Trapezoidal* | |
| Accel Jerk, Decel Jerk / Units | 100 / *% of Time* | Ignorados con perfil trapezoidal |
| Merge / Merge Speed | *Disabled* / *Programmed* | |

Para detener el jog, usa un MAS con *Stop Type* = *Jog*.

### 3.6 Movimiento a posición (MAM)

1. Rung nuevo con un *Examine On* de `Axis_Profile` y el bloque **MAM**. Escoge el eje:

   <p align="center"><img src="img/f40-asignacion-del-eje-sobre-el-que.png" alt="Selección del eje en el MAM" width="760"></p>
   <p align="center"><sub><b>Figura 40.</b> Selección del eje en el MAM</sub></p>

2. *Profile*: **Trapezoidal**:

   <p align="center"><img src="img/f41-perfil-de-movimiento-para-el-bloque.png" alt="Perfil trapezoidal en el MAM" width="760"></p>
   <p align="center"><sub><b>Figura 41.</b> Perfil trapezoidal en el MAM</sub></p>

3. *Move Type* **0** (absoluto), *Position* **10** (en las unidades del escalado de la guía 3, cm), *Speed* **25 % of Maximum**:

   <p align="center"><img src="img/f42-configuracion-de-parametros-del-bloque-funcional.png" alt="Tipo de movimiento, posición y velocidad del MAM" width="760"></p>
   <p align="center"><sub><b>Figura 42.</b> Tipo de movimiento, posición y velocidad del MAM</sub></p>

4. *Accel Rate* y *Decel Rate* **15 % of Maximum** (perfil simétrico):

   <p align="center"><img src="img/f43-configuracion-de-parametros-del-bloque-funcional.png" alt="Aceleración y desaceleración del MAM" width="760"></p>
   <p align="center"><sub><b>Figura 43.</b> Aceleración y desaceleración del MAM</sub></p>

5. El resto de operandos:

   <p align="center"><img src="img/f44-configuracion-de-parametros-del-bloque-funcional.png" alt="Jerk, Merge y demás operandos del MAM" width="760"></p>
   <p align="center"><sub><b>Figura 44.</b> Jerk, Merge y demás operandos del MAM</sub></p>

| Operando | Valor 2015 | Comentario |
| --- | --- | --- |
| Move Type | 0 | Absoluto |
| Position | 10 | cm |
| Speed / Units | 25 / *% of Maximum* | |
| Accel, Decel / Units | 15 / *% of Maximum* | |
| Profile | *Trapezoidal* (luego prueba *S-curve*) | |
| Accel Jerk, Decel Jerk / Jerk Units | 100 / *% of Time* | Solo se usan con *S-curve* |
| Merge / Merge Speed | *Disabled* / *Programmed* | |
| Lock Position, Lock Direction, Event Distance, Calculated Data | 0, *None*, 0, 0 | Funciones no usadas aquí |

> [!NOTE]
> **Corrección a la guía de 2015.** La guía configuraba *jerk* 100 con perfil trapezoidal y explicaba que "el controlador evitará al máximo el jerk". Con perfil trapezoidal ese valor no tiene efecto.

### 3.7 Engranaje electrónico (MAG)

1. Rung nuevo con un *Examine On* de `Axis_Gear` y el bloque **MAG**. Escoge el eje esclavo y el maestro. En el ejemplo de 2015, el eje Y es esclavo del eje X:

   <p align="center"><img src="img/f45-configuracion-de-parametros-del-bloque-funcional.png" alt="Ejes esclavo y maestro del MAG" width="760"></p>
   <p align="center"><sub><b>Figura 45.</b> Ejes esclavo y maestro del MAG</sub></p>

2. Configura el resto:

   <p align="center"><img src="img/f46-configuracion-de-parametros-del-bloque-funcional.png" alt="MAG configurado" width="760"></p>
   <p align="center"><sub><b>Figura 46.</b> MAG configurado</sub></p>

| Operando | Valor 2015 | Comentario |
| --- | --- | --- |
| Motion Control | `eje_x.MAG` | Tag del bloque |
| Direction | 0 | Mismo sentido que el maestro |
| Ratio | 1 | Unidades del esclavo por unidad del maestro |
| Slave Counts, Master Counts | 0 | Solo se usan con *Ratio Format* = *Fraction Slave/Master Counts* |
| Master Reference | *Actual* | Sigue la posición medida del maestro (ver preguntas) |
| Ratio Format | *Real* | La relación se da como número real |
| Clutch | *Enabled* | El esclavo acelera hasta la velocidad del maestro en lugar de saltar a ella |
| Accel Rate / Units | 125 / *Units per sec²* | Aceleración del embrague |

Los demás campos van en 0. Detén el engranaje con MAS tipo *Gear* sobre el esclavo.

> [!NOTE]
> En la etiquetadora, el engranaje que importa es **X esclavo de la banda**: es el que hace que el cabezal siga a la caja ([guía 6](../guia-6-secuencia-de-la-etiquetadora/README.md)).

### 3.8 Reconfigurar los bloques de la guía 4

Cambia los tags sueltos de la guía 4 por los miembros del tipo de dato:

- Bloques del grupo (MGS, MGSD, MGSR) y de reinicio (MAFR, MASR): en *Motion Control* despliega el tag `Drive` y escoge el miembro. Por ejemplo, `DriverMGSD` pasa a ser `Drive.MGSD`.
- Bloques de cada eje (MSO, MSF): usa el tag del eje. Por ejemplo, el MSO del eje X pasa de `DriverMSO` a `eje_x.MSO`. Repite para cada eje.

## 4. Experimentos

### A. Trapezoidal contra curva S

1. Ejecuta el MAM de 3.6 con perfil trapezoidal y captura la tendencia de `ActualPosition`, `ActualVelocity` y la aceleración comandada del eje.
2. Repite con *S-curve* y *Jerk Units* = *% of Time* con 50 y con 100.
3. Compara tiempo total, velocidad máxima y forma de la aceleración con la figura de 1.4.

### B. Error de seguimiento

En los servos reales, agrega a la tendencia la posición comandada, la real y el error de posición del eje. Los nombres exactos de los miembros están en *Controller Tags* (por ejemplo `CommandPosition`, `ActualPosition` y `PositionError`).

- ¿Cuál es el error máximo y en qué tramo del perfil ocurre?
- ¿Cambia con curva S? ¿Y con *Application Type* = *Tracking* (guía 3)?
- Con ejes virtuales el error es cero: es lo que el gemelo no te muestra si solo trabajas con ejes virtuales.

### C. Engranaje

Con el maestro en jog lento, activa el MAG y compara en la tendencia las velocidades del maestro y del esclavo, con y sin *Clutch*.

## Resultados esperados

Puedes crear un tipo de dato propio con los tags de las instrucciones y configurar con él los bloques de parada, de estado y de movimiento de los tres ejes.

## Verificación

- [ ] El tipo de dato de instrucciones está creado y todos los bloques usan sus miembros.
- [ ] MAH, MAJ, MAM, MAS y MAG funcionan en los tres ejes.
- [ ] Habilitar y mover son órdenes separadas.
- [ ] Tienes las tendencias trapezoidal y curva S, y el error de seguimiento con los servos reales.

## Preguntas

1. Con *Ratio Format* = *Real*, si la banda y X están escalados ambos en cm de recorrido lineal, ¿qué relación hace que el cabezal viaje exactamente a la velocidad de la caja?
2. ¿Qué cambia si *Master Reference* es *Command* en lugar de *Actual*? Piensa en el ruido de la medición y en el error de seguimiento del maestro.
3. ¿Qué movimiento de la formadora del proyecto industrial convendría hacer en curva S, y cuánto tiempo de ciclo cuesta?
4. ¿Por qué con *Merge* deshabilitado un segundo MAM no arranca hasta que el primero termina?

## Referencias

- Rockwell Automation. *Studio 5000 Logix Designer Level 4: Motion Programming Using Ladder Logic*, 2013.
- Rockwell Automation. *Logix 5000 Controllers Motion Instructions* (MOTION-RM002). Documentación en línea: [MAM](https://www.rockwellautomation.com/en-dk/docs/studio-5000-logix-designer/38-00/contents-ditamap/instruction-set/instructions/motion-axis-move--mam-.html), [MAJ](https://www.rockwellautomation.com/en-hu/docs/studio-5000-logix-designer/37-00/contents-ditamap/instruction-set/instructions/motion-move-instructions/motion-axis-jog--maj-.html), [MAS](https://www.rockwellautomation.com/en-fi/docs/studio-5000-logix-designer/37-00/contents-ditamap/instruction-set/instructions/motion-move-instructions/motion-axis-stop--mas-.html).
- PLCopen. *Function Blocks for Motion Control* ([plcopen.org](https://plcopen.org/technical-activities/motion-control)).
