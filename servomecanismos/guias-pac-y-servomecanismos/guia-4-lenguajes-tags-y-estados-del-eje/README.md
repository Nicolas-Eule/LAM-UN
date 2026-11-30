# Guía 4 · Lenguajes de programación, tags y estados del eje

[← Guía 3](../guia-3-escalado-y-puesta-en-marcha/README.md) · [Índice de guías](../README.md) · Siguiente: [Guía 5 · Instrucciones de movimiento →](../guia-5-instrucciones-de-movimiento/README.md)

*Basada en la Guía 4, Aspectos de programación de movimiento I de III (junio de 2015). Contiene todas las figuras de la guía original, en el orden del procedimiento.* Etapa 2 · Programación de movimiento.

## Objetivos

Al terminar esta guía podrás:

1. Reconocer los lenguajes de la IEC 61131-3 y saber cuándo conviene cada uno.
2. Crear tags internos y tags *alias* asociados a entradas y salidas físicas.
3. Programar en Ladder la habilitación de los servos, las paradas del grupo de ejes y el reinicio de fallas.
4. Predecir y medir qué hace un eje ante cada tipo de parada.

> [!IMPORTANT]
> Lo primero que se diseña en una máquina es **cómo se detiene**. Por eso esta guía va antes de cualquier movimiento.

## Para qué te sirve

| En los proyectos del curso | En tu vida profesional |
| --- | --- |
| La rutina de paradas y fallas de esta guía es la base del programa de la etiquetadora en el [proyecto final](../../03-proyecto-final/README.md). En la formadora del [proyecto industrial](../../02-proyecto-industrial/README.md), `STOP_ALL`, `START_ALL` y las paradas MAS siguen esta misma lógica. | Tags con nombres claros, alias para las E/S y una lógica de paradas bien pensada son lo que distingue un programa mantenible de uno que nadie se atreve a tocar. Y entender la diferencia entre una parada por programa y una función de seguridad certificada es una responsabilidad del ingeniero que pone en marcha una máquina. |

## 1. Marco teórico

### 1.1 Cómo se desarrolla un programa de autómata

Un programa de autómata se desarrolla igual que cualquier software:

1. Desarrollar la lógica que resuelve el problema.
2. Escribirla en un lenguaje de programación (codificación).
3. Compilarla al lenguaje de la máquina.
4. Probarla y depurarla.
5. **Documentarla.** Quien escribe el código sabe qué hace cada sección; meses después, ni él lo recordará. Los comentarios y descripciones son para el programador futuro y para quien mantenga la máquina.

Un autómata permite definir variables (nombre y tipo de dato), asociar entradas y salidas digitales y análogas, simular el proceso, descargar y cargar el programa, monitorear su ejecución y documentar variables, alarmas y demás elementos del proceso.

### 1.2 Tipos de datos

Para declarar una variable hay que saber de dónde viene el dato y qué tamaño tiene. La IEC 61131-3 define, entre otros, booleanos (`BOOL`), enteros (`INT`), reales (`REAL`), `BYTE`, `WORD`, fechas, horas y cadenas. Los más usados en Logix:

| Tipo | Contenido | Ejemplo |
| --- | --- | --- |
| `BOOL` | 1 bit | Pulsadores, testigos, bits de etapa |
| `SINT`, `INT`, `DINT` | Enteros de 8, 16 y 32 bits | Contadores, paso de una secuencia |
| `REAL` | Punto flotante de 32 bits | Posiciones, velocidades |
| `TIMER`, `COUNTER` | Estructuras de temporizador y contador | `T1.PRE`, `T1.ACC`, `T1.DN` |
| `MOTION_INSTRUCTION` | Estado de una instrucción de movimiento | `.EN`, `.DN`, `.ER`, `.IP`, `.PC` |
| `AXIS_CIP_DRIVE`, `AXIS_VIRTUAL` | Un eje y todos sus datos | `Eje_X.ActualPosition` |
| UDT | Estructura definida por el usuario | `Mov_X.MSO` |

### 1.3 Lenguajes de programación de la IEC 61131-3

Hay lenguajes gráficos (Ladder, bloques de funciones, SFC) y textuales (texto estructurado y la antigua lista de instrucciones). Studio 5000 admite LD, FBD, ST y SFC en el mismo proyecto; TIA Portal de Siemens los llama LAD, FBD, SCL y GRAPH. **En estas guías se programa en Ladder.**

#### Diagrama de escalera (LD, Ladder)

Nació en Estados Unidos a partir de los esquemas eléctricos de control con relés: el técnico de mantenimiento lo lee como un plano eléctrico.

<p align="center"><img src="img/f01-ejemplo-ladder.png" alt="Ejemplo de Ladder" width="420"></p>
<p align="center"><sub><b>Figura 1.</b> Ejemplo de Ladder</sub></p>

<p align="center"><img src="img/f02-ejemplo-ladder.png" alt="Ejemplo de Ladder: C se activa si A está activo y B no" width="260"></p>
<p align="center"><sub><b>Figura 2.</b> Ejemplo de Ladder: C se activa si A está activo y B no</sub></p>

Símbolos básicos de la norma:

| Símbolo | Nombre | Qué hace |
| --- | --- | --- |
| <img src="img/f03-pagina-6.png" alt="Contacto normalmente abierto" height="34"> | Contacto NA (normalmente abierto) | Verdadero cuando su bit vale 1. Representa una entrada, una variable interna o un bit del sistema |
| <img src="img/f04-pagina-6.png" alt="Contacto normalmente cerrado" height="34"> | Contacto NC (normalmente cerrado) | Verdadero cuando su bit vale 0 |
| <img src="img/f05-pagina-6.png" alt="Bobina" height="34"> | Bobina | Se activa (vale 1) cuando la combinación a su izquierda es verdadera. Suele representar una salida o una variable interna |
| <img src="img/f06-pagina-7.png" alt="Bobina negada" height="34"> | Bobina negada | Complemento de la bobina: vale 1 cuando la combinación a su izquierda es falsa |
| <img src="img/f07-pagina-7.png" alt="Bobina SET" height="26"> | Bobina SET | Una vez en 1, solo vuelve a 0 con su bobina RESET. Sirve para memorizar bits |
| <img src="img/f08-pagina-7.png" alt="Bobina RESET" height="50"> | Bobina RESET | Pone en 0 un bit activado con SET |
| <img src="img/f09-pagina-7.png" alt="Bobina JUMP" height="26"> | Bobina JUMP | Salta a una etiqueta del programa; se usa para subprogramas |

En Studio 5000 estos símbolos se llaman así (no hay bobina negada; se usa un contacto XIO):

| Instrucción | Símbolo | Es verdadera / hace |
| --- | --- | --- |
| **XIC** · *Examine If Closed* (*Examine On*) | `─] [─` | Verdadera si el bit vale 1 |
| **XIO** · *Examine If Open* (*Examine Off*) | `─]/[─` | Verdadera si el bit vale 0 |
| **OTE** · *Output Energize* | `─( )─` | Pone el bit en 1 mientras el rung sea verdadero, y en 0 cuando no |
| **OTL** · *Output Latch* | `─(L)─` | Pone el bit en 1 y lo deja así (SET) |
| **OTU** · *Output Unlatch* | `─(U)─` | Pone el bit en 0 (RESET) |
| *Branch* | | Ramas en paralelo: una OR lógica en las condiciones o varias salidas a la vez |

#### Lista de instrucciones (IL)

Lenguaje textual de origen europeo, parecido al ensamblador; exige más conocimiento que Ladder o los lenguajes gráficos.

<p align="center"><img src="img/f10-ejemplo-lista-de-instrucciones.png" alt="Ejemplo de lista de instrucciones" width="200"></p>
<p align="center"><sub><b>Figura 10.</b> Ejemplo de lista de instrucciones</sub></p>

<p align="center"><img src="img/f11-ejemplo-lista-de-instrucciones.jpg" alt="Ejemplo de lista de instrucciones" width="420"></p>
<p align="center"><sub><b>Figura 11.</b> Ejemplo de lista de instrucciones</sub></p>

> [!NOTE]
> **Actualización respecto a 2015.** La lista de instrucciones (IL) se declaró obsoleta en la IEC 61131-3 edición 3 (2013) y se retiró en la edición 4 (2025). Studio 5000 no la usa.

#### Diagrama de bloques de funciones (FBD)

Muy común en la industria de procesos. Describe el programa como bloques gráficos interconectados, como un circuito electrónico: es un flujo de señales entre elementos de procesamiento.

<p align="center"><img src="img/f12-ejemplo-diagramas-de-bloques-funcionales.png" alt="Ejemplo de diagrama de bloques de funciones" width="420"></p>
<p align="center"><sub><b>Figura 12.</b> Ejemplo de diagrama de bloques de funciones</sub></p>

<p align="center"><img src="img/f13-ejemplo-diagramas-de-bloques-funcionales.png" alt="Ejemplo de diagrama de bloques de funciones" width="220"></p>
<p align="center"><sub><b>Figura 13.</b> Ejemplo de diagrama de bloques de funciones</sub></p>

#### Texto estructurado (ST)

Lenguaje de alto nivel con raíces en Ada, Pascal y C. Tiene condicionales (`IF-THEN-ELSE`, `CASE`) y ciclos (`FOR`, `WHILE`, `REPEAT`), que se pueden anidar. Conviene para cálculos, algoritmos y máquinas de estado.

<p align="center"><img src="img/f14-ejemplo-texto-estructurado.jpg" alt="Ejemplo de texto estructurado" width="420"></p>
<p align="center"><sub><b>Figura 14.</b> Ejemplo de texto estructurado</sub></p>

<p align="center"><img src="img/f15-ejemplo-texto-estructurado.png" alt="Ejemplo de texto estructurado" width="300"></p>
<p align="center"><sub><b>Figura 15.</b> Ejemplo de texto estructurado</sub></p>

#### Diagrama de funciones secuenciales (SFC)

Describe gráficamente el comportamiento secuencial de un programa. Deriva de las redes de Petri y del Grafcet (IEC 60848). Tiene **pasos**, cada uno asociado a acciones, y **transiciones**: cuando la condición de una transición se cumple, se desactiva el paso anterior y se activa el siguiente. Cada acción se puede programar en cualquier lenguaje IEC, y puede haber secuencias alternativas o paralelas, como las de un proceso por lotes.

<p align="center"><img src="img/f16-ejemplo-secuancial-flow-char-sfc.png" alt="Ejemplo de SFC" width="260"></p>
<p align="center"><sub><b>Figura 16.</b> Ejemplo de SFC</sub></p>

<p align="center"><img src="img/f17-ejemplo-secuancial-flow-char-sfc.jpg" alt="Ejemplo de SFC con acciones" width="420"></p>
<p align="center"><sub><b>Figura 17.</b> Ejemplo de SFC con acciones</sub></p>

| Lenguaje | Cuándo conviene |
| --- | --- |
| **LD** | Lógica discreta, enclavamientos y diagnóstico en planta |
| **FBD** | Control de procesos, lazos PID, flujo de señales |
| **ST** | Cálculos, algoritmos, manejo de datos, máquinas de estado con `CASE` |
| **SFC** | Secuencias de etapas y transiciones |

## 2. Materiales

- PAC 1769-L30ERM y computador con Studio 5000.

  <p align="center"><img src="img/f18-segmento-del-controlador-1769-l30rm.png" alt="Controlador 1769-L30ERM" width="320"></p>
  <p align="center"><sub><b>Figura 18.</b> Controlador 1769-L30ERM</sub></p>

  <p align="center"><img src="img/f19-software-studio-5000.jpg" alt="Studio 5000" width="320"></p>
  <p align="center"><sub><b>Figura 19.</b> Studio 5000</sub></p>

- Por cada eje: servomotor MPL-A230P-HJ72AA, cable de potencia (naranja), cable de realimentación (negro), filtro de línea a 110 V, cable Ethernet y drive Kinetix 350 2097-V31PR2-LM.

<table>
  <tr>
    <td align="center">

<p align="center"><img src="img/f20-servomotor-mpl-a230p-hj72aa.jpg" alt="Servomotor MPL-A230P-HJ72AA" width="130"></p>
<p align="center"><sub><b>Figura 20.</b> Servomotor MPL-A230P-HJ72AA</sub></p>

</td>
    <td align="center">

<p align="center"><img src="img/f21-cable-de-potencia.jpg" alt="Cable de potencia" width="150"></p>
<p align="center"><sub><b>Figura 21.</b> Cable de potencia</sub></p>

</td>
    <td align="center">

<p align="center"><img src="img/f22-cable-para-conexion-del-encoder.png" alt="Cable de realimentación (encoder)" width="170"></p>
<p align="center"><sub><b>Figura 22.</b> Cable de realimentación (encoder)</sub></p>

</td>
    <td align="center">

<p align="center"><img src="img/f26-driver-2097-v31pr2-lm.jpg" alt="Drive Kinetix 350 2097-V31PR2-LM" width="110"></p>
<p align="center"><sub><b>Figura 26.</b> Drive Kinetix 350 2097-V31PR2-LM</sub></p>

</td>
  </tr>
  <tr>
    <td align="center">

<p align="center"><img src="img/f23-pagina-11.jpg" alt="Filtro de línea" width="200"></p>
<p align="center"><sub><b>Figura 23.</b> Filtro de línea</sub></p>

</td>
    <td align="center">

<p align="center"><img src="img/f24-filtro-de-linea-industrial-con-entrada.jpg" alt="Filtro de línea con clavija industrial de tres patas" width="200"></p>
<p align="center"><sub><b>Figura 24.</b> Filtro de línea con clavija industrial de tres patas</sub></p>

</td>
    <td align="center" colspan="2">

<p align="center"><img src="img/f25-cable-ethernet.jpg" alt="Cable Ethernet" width="180"></p>
<p align="center"><sub><b>Figura 25.</b> Cable Ethernet</sub></p>

</td>
  </tr>
</table>

## 3. Instrucciones de estado del eje y del grupo

Las instrucciones de movimiento usan un tag de tipo `MOTION_INSTRUCTION`, donde el controlador guarda su estado mientras se ejecutan. **Cada instrucción necesita su propio tag.** En el ejemplo, `DriverMSO` guarda el estado del bloque MSO:

<p align="center"><img src="img/f27-bloque-mso-con-etiqueta-drivermso-del.png" alt="Bloque MSO con su tag DriverMSO de tipo MOTION_INSTRUCTION" width="420"></p>
<p align="center"><sub><b>Figura 27.</b> Bloque MSO con su tag DriverMSO de tipo MOTION_INSTRUCTION</sub></p>

Como hacen falta muchos tags, se puede crear un tipo de dato definido por el usuario que los agrupe (sección 5.5).

| Instrucción | Qué hace | Detalle que importa |
| --- | --- | --- |
| **MGS** · Motion Group Stop | Detiene todos los ejes del grupo | *Stop Mode*: **Programmed**, cada eje con su método configurado; **Fast Stop**, desaceleración máxima y el servo sigue activo; **Fast Disable**, desaceleración máxima y luego servo deshabilitado |
| **MGSD** · Motion Group Shutdown | Lleva todos los ejes del grupo a *shutdown* | |
| **MGSR** · Motion Group Shutdown Reset | Saca el grupo de *shutdown* y lo deja preparado | Si todos los ejes se recuperan, se cierran los contactos OK |
| **MAFR** · Motion Axis Fault Reset | Borra **todas** las fallas de movimiento de un eje | No recupera nada (no enciende el servo): si la causa sigue, la falla vuelve |
| **MASR** · Motion Axis Shutdown Reset | Saca un eje de *shutdown* y lo deja preparado | Puede cerrar los contactos OK |
| **MSO** · Motion Servo On | Habilita el drive y cierra el lazo del servo | **No mueve el eje.** Se requiere antes de cualquier movimiento, excepto MAH |
| **MSF** · Motion Servo Off | Deshabilita el drive y abre el lazo | El controlador sigue leyendo la posición. Un eje en movimiento queda sin par: como el motor del laboratorio no tiene freno, sigue girando hasta detenerse por fricción |

<p align="center"><img src="img/f28-bloque-motion-group-stop.png" alt="Bloque MGS (Motion Group Stop)" width="440"></p>
<p align="center"><sub><b>Figura 28.</b> Bloque MGS (Motion Group Stop)</sub></p>

<p align="center"><img src="img/f29-bloque-motion-group-shutdown-reset.png" alt="Bloque MGSR (Motion Group Shutdown Reset)" width="480"></p>
<p align="center"><sub><b>Figura 29.</b> Bloque MGSR (Motion Group Shutdown Reset)</sub></p>

<p align="center"><img src="img/f30-bloque-motion-axis-fault-reset.png" alt="Bloque MAFR (Motion Axis Fault Reset)" width="460"></p>
<p align="center"><sub><b>Figura 30.</b> Bloque MAFR (Motion Axis Fault Reset)</sub></p>

<p align="center"><img src="img/f31-bloque-motion-axis-shutdown-reset.png" alt="Bloque MASR (Motion Axis Shutdown Reset)" width="460"></p>
<p align="center"><sub><b>Figura 31.</b> Bloque MASR (Motion Axis Shutdown Reset)</sub></p>

<p align="center"><img src="img/f32-bloque-motion-servo-on.png" alt="Bloque MSO (Motion Servo On)" width="460"></p>
<p align="center"><sub><b>Figura 32.</b> Bloque MSO (Motion Servo On)</sub></p>

<p align="center"><img src="img/f33-bloque-motion-servo-off.png" alt="Bloque MSF (Motion Servo Off)" width="460"></p>
<p align="center"><sub><b>Figura 33.</b> Bloque MSF (Motion Servo Off)</sub></p>

### Modelo simplificado de estados de un eje

```mermaid
stateDiagram-v2
    direction TB
    OFF: Servo apagado
    ON: Servo encendido<br/>(quieto, con par)
    MOV: En movimiento
    F: Con falla
    SD: Shutdown
    [*] --> OFF
    OFF --> ON: MSO
    ON --> MOV: MAM, MAJ, MAG, MAH
    MOV --> ON: fin del movimiento o MAS
    ON --> OFF: MSF
    MOV --> OFF: MSF (queda libre)
    ON --> F: falla
    MOV --> F: falla
    F --> OFF: MAFR (si la causa se corrigió)
    OFF --> SD: MGSD
    ON --> SD: MGSD
    SD --> OFF: MASR o MGSR
```

<p align="center"><sub>Modelo didáctico simplificado. Studio 5000 maneja más estados internos del eje (por ejemplo, <i>Stopping</i>, <i>Start Inhibited</i>); consulta el estado real en el tag del eje.</sub></p>

### Dos niveles de parada: no son lo mismo

| | Parada por programa | Seguridad funcional |
| --- | --- | --- |
| Quién la ejecuta | La lógica Ladder del PAC | Circuito cableado y función Safe Torque-Off (STO) del drive |
| Ejemplos | MAS, MGS, MGSD, MSF, un pulsador de parada leído por una entrada digital | Paro de emergencia que corta el par del motor sin pasar por el programa |
| Depende de | Que el programa, el PAC y la red funcionen | Solo del cableado y del drive |
| Sirve para | Detener la secuencia de forma ordenada | Proteger a las personas ante cualquier falla |

> [!NOTE]
> **Corrección a la guía de 2015.** La guía original llamaba a MGS, MGSD, MSO y similares "bloques orientados a seguridad y paradas de emergencia". Son instrucciones de estado del eje y del grupo: necesarias, pero no reemplazan el paro de emergencia cableado ni una función de seguridad certificada (ISO 13849-1, IEC 62061).

## 4. Procedimiento: Program Tags y MainRoutine

En el árbol, **Tasks → MainTask → MainProgram** tiene dos elementos: **Program Tags** (las variables locales del programa) y **MainRoutine** (la rutina principal).

1. Abre **Program Tags**:

   <p align="center"><img src="img/f34-pantalla-program-tags.jpg" alt="Ventana Program Tags" width="760"></p>
   <p align="center"><sub><b>Figura 34.</b> Ventana Program Tags</sub></p>

2. En la parte inferior hay dos pestañas: **Monitor Tags** solo muestra los valores; para crear o modificar variables usa **Edit Tags**.

   <p align="center"><img src="img/f35-pestanas-ventana-program-tags.png" alt="Pestañas Monitor Tags y Edit Tags" width="760"></p>
   <p align="center"><sub><b>Figura 35.</b> Pestañas Monitor Tags y Edit Tags</sub></p>

   Aquí crearás las variables del programa y su relación con los bits de las entradas y salidas.

3. Abre **MainRoutine**. Aquí se escribe el programa en Ladder.

   <p align="center"><img src="img/f36-pantalla-mainroutine.jpg" alt="Ventana MainRoutine" width="760"></p>
   <p align="center"><sub><b>Figura 36.</b> Ventana MainRoutine</sub></p>

   El rung 0 tiene una **e** a la izquierda: indica un error, porque el rung está vacío. Solo se programa en los rungs numerados; el último, sin número, marca el final del programa (*End*). Los rungs nuevos se numeran 1, 2, 3…

> [!TIP]
> Los tags que debe leer o escribir un HMI o el gemelo digital conviene crearlos en **Controller Tags** (globales). Los Program Tags también se pueden acceder por OPC, pero con el prefijo del programa.

## 5. Procedimiento: declarar las variables

### 5.1 Tags internos ("virtuales")

Un tag interno no está asociado a una entrada física: se acciona desde el software (o desde un HMI o el gemelo).

1. En **Edit Tags**, escribe el nombre en *Name*: `STOP_ALL`.

   <p align="center"><img src="img/f37-nombre-de-variable-virtual-stop-all.jpg" alt="Nombre del tag STOP_ALL" width="760"></p>
   <p align="center"><sub><b>Figura 37.</b> Nombre del tag STOP_ALL</sub></p>

2. En *Data Type*, pulsa el botón <img src="img/f38-pagina-17.png" alt="botón de selección" height="22"> y escoge **BOOL** (es una variable de encendido y apagado). También puedes escribir `BOOL`.

   <p align="center"><img src="img/f39-tipo-de-variable-para-el-stop.jpg" alt="Selección del tipo BOOL para STOP_ALL" width="760"></p>
   <p align="center"><sub><b>Figura 39.</b> Selección del tipo BOOL para STOP_ALL</sub></p>

3. En *Description* escribe para qué sirve; aparecerá sobre el contacto en Ladder, así que sé concreto. En *External Access* deja **Read/Write**: así el tag se puede leer y escribir desde fuera del programa.

   <p align="center"><img src="img/f40-descripcion-variable-stop-all.png" alt="Descripción de STOP_ALL" width="620"></p>
   <p align="center"><sub><b>Figura 40.</b> Descripción de STOP_ALL</sub></p>

4. Crea igual `START_ALL`, que arranca todo el proceso:

   <p align="center"><img src="img/f41-creacion-de-la-variable-star-all.jpg" alt="Creación de START_ALL" width="760"></p>
   <p align="center"><sub><b>Figura 41.</b> Creación de START_ALL</sub></p>

   > [!NOTE]
   > **Corrección a la guía de 2015.** El texto original escribe `STAR_ALL`; el nombre correcto, y el que aparece en las capturas, es `START_ALL`.

5. Crea `FaultResetBtn`, que reinicia las fallas del sistema. Los tres tags internos quedan así:

   <p align="center"><img src="img/f42-variables-virtuales-creadas-correctamente.jpg" alt="Los tres tags internos creados" width="760"></p>
   <p align="center"><sub><b>Figura 42.</b> Los tres tags internos creados</sub></p>

| Tag | Función |
| --- | --- |
| `STOP_ALL` | Detiene todo el sistema desde el software |
| `START_ALL` | Habilita el sistema completo |
| `FaultResetBtn` | Reinicia las fallas de los ejes |

### 5.2 Tags alias para las entradas y salidas físicas

Un **alias** es un nombre legible para una dirección física. En vez de programar con `Local:4:I.Data.0`, programas con `Parada_Emergencia`; si mañana el cable cambia de borne, cambias el alias y no el programa.

1. Escribe `Parada_Emergencia` en *Name*. En la columna *Alias For*, haz clic en la celda y luego en el botón <img src="img/f43-pagina-19.png" alt="botón desplegable" height="22">. Se abre el selector de bits (para cerrarlo, haz clic en la fila vacía bajo el último tag).

   <p align="center"><img src="img/f44-ventana-emergente-correlacion-de-bits.jpg" alt="Selector de bits de Alias For" width="760"></p>
   <p align="center"><sub><b>Figura 44.</b> Selector de bits de Alias For</sub></p>

2. Como se configuró en la guía 1, el slot 4 son las entradas digitales y el slot 5 las salidas. Ubica el módulo de entradas (la parada es un pulsador físico):

   <p align="center"><img src="img/f45-seleccion-del-modulo-de-entradas-digitales.jpg" alt="Selección del módulo de entradas digitales" width="760"></p>
   <p align="center"><sub><b>Figura 45.</b> Selección del módulo de entradas digitales</sub></p>

3. Expande el módulo con <img src="img/f46-pagina-19.png" alt="botón expandir" height="22"> y escoge **Local:4:I.Data**, donde están los bits de entrada (`Local:4:I.Fault` contiene las fallas del módulo):

   <p align="center"><img src="img/f47-ventana-con-los-bit-disponibles-para.jpg" alt="Bits disponibles de Local:4:I.Data" width="760"></p>
   <p align="center"><sub><b>Figura 47.</b> Bits disponibles de Local:4:I.Data</sub></p>

4. Haz clic en el bit **0**. El bit queda "hundido": ya está asignado a un tag.

   <p align="center"><img src="img/f48-seleccion-del-bit-para-la-variable.jpg" alt="Bit 0 asignado a Parada_Emergencia" width="760"></p>
   <p align="center"><sub><b>Figura 48.</b> Bit 0 asignado a Parada_Emergencia</sub></p>

5. Crea los alias de `Servo_On` (energiza los servomotores) y `Servo_Off` (los desenergiza) con otros bits de entrada. **No asignes el mismo bit a dos tags.**

6. Crea las salidas con el módulo del slot 5 (`Local:5:O.Data`). `Testigo` es una salida que enciende un piloto:

   <p align="center"><img src="img/f49-declaracion-de-la-variable-de-salida.jpg" alt="Alias de la salida Testigo" width="760"></p>
   <p align="center"><sub><b>Figura 49.</b> Alias de la salida Testigo</sub></p>

7. Al terminar, *Program Tags* queda así:

   <p align="center"><img src="img/f50-ventana-program-tags-con-la-declaracion.jpg" alt="Program Tags con todos los tags declarados" width="760"></p>
   <p align="center"><sub><b>Figura 50.</b> Program Tags con todos los tags declarados</sub></p>

Asignación usada en esta guía:

| Tag | Alias | Función |
| --- | --- | --- |
| `Parada_Emergencia` | `Local:4:I.Data.0` | Pulsador de parada (normalmente cerrado) |
| `Servo_On` | `Local:4:I.Data.1` | Habilitar los servos |
| `Servo_Off` | `Local:4:I.Data.2` | Deshabilitar los servos |
| `Testigo` | `Local:5:O.Data.0` | Piloto de sistema habilitado |
| `Testigo_Parada` | `Local:5:O.Data.2` | Piloto de parada activa (sección 6.8) |

> [!NOTE]
> La [guía 6](../guia-6-secuencia-de-la-etiquetadora/README.md) agrega más entradas (inicio de operación, sensor de caja) y reorganiza los bits. Lo importante es que el mapa de E/S de tu programa coincida con el cableado de tu estación y esté documentado.

## 6. Procedimiento: el programa en Ladder

### 6.1 Reconocer el editor

Vuelve a **MainRoutine**. Sobre el rung está la barra de instrucciones, agrupada por pestañas:

<p align="center"><img src="img/f51-reconocimientos-de-componentes-del-lenguaje-ladder.png" alt="Editor Ladder: rung 0 y barra de instrucciones" width="760"></p>
<p align="center"><sub><b>Figura 51.</b> Editor Ladder: rung 0 y barra de instrucciones</sub></p>

Los primeros íconos que usarás (pestaña *Favorites*):

| Ícono | Qué hace |
| --- | --- |
| <img src="img/f52-pagina-22.png" alt="Nuevo rung" height="22"> | Nuevo rung, debajo del seleccionado |
| <img src="img/f53-pagina-22.png" alt="Branch" height="22"> | *Branch*: ramas en paralelo, para condiciones o para salidas |
| <img src="img/f54-pagina-22.png" alt="Examine On" height="22"> | Contacto normalmente abierto (*Examine On*, XIC) |
| <img src="img/f55-pagina-22.png" alt="Examine Off" height="22"> | Contacto normalmente cerrado (*Examine Off*, XIO) |
| <img src="img/f56-pagina-22.png" alt="Output Energize" height="22"> | Salida (*Output Energize*, OTE) |

Los contactos (condiciones) van a la izquierda del rung y las salidas e instrucciones al final, a la derecha.

### 6.2 Rung 0: las paradas

1. Con el rung 0 seleccionado, haz clic en *Examine On* (o arrástralo sobre el rung):

   <p align="center"><img src="img/f57-postura-del-examine-on-sobre-el.png" alt="Examine On sobre el rung 0" width="760"></p>
   <p align="center"><sub><b>Figura 57.</b> Examine On sobre el rung 0</sub></p>

2. Haz clic en el signo **?** sobre el contacto y escoge el tag. Doble clic en `STOP_ALL`:

   <p align="center"><img src="img/f58-asignacion-de-variable-a-la-entrada.jpg" alt="Asignación del tag STOP_ALL al contacto" width="760"></p>
   <p align="center"><sub><b>Figura 58.</b> Asignación del tag STOP_ALL al contacto</sub></p>

3. Agrega un *Branch* para que el rung se active por dos caminos: el botón interno `STOP_ALL` **o** el pulsador físico `Parada_Emergencia`. Haz clic antes del contacto y luego en el ícono de *Branch*:

   <p align="center"><img src="img/f59-icono-correspondiente-al-branch.png" alt="Ícono Branch" width="760"></p>
   <p align="center"><sub><b>Figura 59.</b> Ícono Branch</sub></p>

   <p align="center"><img src="img/f60-branch-implementado.jpg" alt="Branch insertado" width="760"></p>
   <p align="center"><sub><b>Figura 60.</b> Branch insertado</sub></p>

4. Para ubicar la rama, haz clic sobre ella; con la parte azul más gruesa seleccionada, arrástrala hasta después del contacto y suelta.
5. Dentro de la rama agrega un *Examine Off* con el tag `Parada_Emergencia`:

   <p align="center"><img src="img/f61-branch-con-examine-off-correlacionado-con.jpg" alt="Branch con Examine Off de Parada_Emergencia" width="760"></p>
   <p align="center"><sub><b>Figura 61.</b> Branch con Examine Off de Parada_Emergencia</sub></p>

   El pulsador de parada es **normalmente cerrado**: en reposo la entrada vale 1 y al pulsarlo vale 0. Por eso se examina con **XIO**: el rung se hace verdadero cuando alguien pulsa la parada **o** cuando se corta el cable. Una falla del cableado detiene la máquina en lugar de dejarla sin parada.

6. Las instrucciones de movimiento están en las pestañas **Motion State** y **Motion Group**:

   <p align="center"><img src="img/f62-grupos-de-bloques-funcionales-motion-state.png" alt="Pestaña Motion State" width="760"></p>
   <p align="center"><sub><b>Figura 62.</b> Pestaña Motion State</sub></p>

   <p align="center"><img src="img/f63-grupos-de-bloques-funcionales-motion-group.png" alt="Pestaña Motion Group" width="760"></p>
   <p align="center"><sub><b>Figura 63.</b> Pestaña Motion Group</sub></p>

   Si no ves esas pestañas, desplázate con las flechas <img src="img/f64-pagina-24.png" alt="flechas de las pestañas" height="22"> al final de la barra.

7. De la pestaña *Motion Group* agrega **MGSD** al final del rung (es una salida que depende de los dos pulsadores de parada):

   <p align="center"><img src="img/f65-implementacion-del-bloque-motion-group-shutdown.jpg" alt="Bloque MGSD en el rung 0" width="760"></p>
   <p align="center"><sub><b>Figura 65.</b> Bloque MGSD en el rung 0</sub></p>

8. En *Group* escoge el grupo de movimiento creado en la guía 2:

   <p align="center"><img src="img/f66-seleccion-del-group-creado-con-anterioridad.jpg" alt="Selección del grupo en el MGSD" width="760"></p>
   <p align="center"><sub><b>Figura 66.</b> Selección del grupo en el MGSD</sub></p>

9. Crea el tag `MOTION_INSTRUCTION` del bloque. Hay dos caminos: crear un tag suelto por instrucción, o una estructura que agrupe los de varios bloques (sección 6.9). Aquí se crea suelto: en *Motion Control* escribe el nombre (`DriverMGSD`) y pulsa Enter.

   <p align="center"><img src="img/f67-nombre-de-dato-seleccionado-para-el.jpg" alt="Nombre del tag del MGSD" width="760"></p>
   <p align="center"><sub><b>Figura 67.</b> Nombre del tag del MGSD</sub></p>

10. Clic derecho sobre el nombre → **New "DriverMGSD"**:

    <p align="center"><img src="img/f68-creacion-nuevo-dato-de-tipo-motion.jpg" alt="Menú New Tag sobre el nombre" width="760"></p>
    <p align="center"><sub><b>Figura 68.</b> Menú New Tag sobre el nombre</sub></p>

11. Se abre *New Tag*:

    <p align="center"><img src="img/f69-creacion-de-un-nuevo-dato-de.jpg" alt="Ventana New Tag del tag MOTION_INSTRUCTION" width="760"></p>
    <p align="center"><sub><b>Figura 69.</b> Ventana New Tag del tag MOTION_INSTRUCTION</sub></p>

12. Escribe una descripción, verifica *Read/Write* y pulsa **Create**:

    <p align="center"><img src="img/f70-configuracion-y-creacion-de-la-variable.jpg" alt="Configuración del tag DriverMGSD" width="700"></p>
    <p align="center"><sub><b>Figura 70.</b> Configuración del tag DriverMGSD</sub></p>

13. Agrega un *Branch* sobre el MGSD para poner otro bloque en paralelo:

    <p align="center"><img src="img/f71-branch-sobre-el-bloque-mgsd-para.jpg" alt="Branch sobre el MGSD" width="760"></p>
    <p align="center"><sub><b>Figura 71.</b> Branch sobre el MGSD</sub></p>

14. Agrega **MGS** (*Motion Group Stop*) en la rama: igual que antes, pero haciendo clic después del MGSD y arrastrando la parte azul hasta antes del MGSD.

    <p align="center"><img src="img/f72-bloque-motion-group-stop-mgs-siendo.jpg" alt="MGS arrastrado a la rama" width="760"></p>
    <p align="center"><sub><b>Figura 72.</b> MGS arrastrado a la rama</sub></p>

15. Configura el MGS: grupo, nombre del tag (`DriverMGS`), creación del tag y su configuración:

    <p align="center"><img src="img/f73-seleccion-del-group-correspondiente.jpg" alt="Selección del grupo en el MGS" width="760"></p>
    <p align="center"><sub><b>Figura 73.</b> Selección del grupo en el MGS</sub></p>

    <p align="center"><img src="img/f74-declaracion-del-nombre-de-variable-para.jpg" alt="Nombre del tag del MGS" width="760"></p>
    <p align="center"><sub><b>Figura 74.</b> Nombre del tag del MGS</sub></p>

    <p align="center"><img src="img/f75-creacion-del-nuevo-tipo-de-dato.jpg" alt="Creación del tag DriverMGS" width="760"></p>
    <p align="center"><sub><b>Figura 75.</b> Creación del tag DriverMGS</sub></p>

    <p align="center"><img src="img/f76-creacion-y-configuracion-de-la-variable.jpg" alt="Configuración del tag DriverMGS" width="760"></p>
    <p align="center"><sub><b>Figura 76.</b> Configuración del tag DriverMGS</sub></p>

16. En *Stop Mode* escoge **Fast Stop**: los ejes se detienen con la desaceleración máxima y el servo sigue activo.

    <p align="center"><img src="img/f77-seleccion-del-stop-mode.jpg" alt="Selección del Stop Mode del MGS" width="760"></p>
    <p align="center"><sub><b>Figura 77.</b> Selección del Stop Mode del MGS</sub></p>

### 6.3 Rung 1: arranque

1. Agrega un rung nuevo. Para volver a ver los contactos, abre la pestaña *Favorites*.

   <p align="center"><img src="img/f78-procedimiento-para-agregar-un-nuevo-escalon.jpg" alt="Agregar un rung nuevo" width="760"></p>
   <p align="center"><sub><b>Figura 78.</b> Agregar un rung nuevo</sub></p>

2. Agrega un *Examine On* con `START_ALL`:

   <p align="center"><img src="img/f79-ventana-con-la-un-nuevo-examine.jpg" alt="Examine On de START_ALL en el rung 1" width="760"></p>
   <p align="center"><sub><b>Figura 79.</b> Examine On de START_ALL en el rung 1</sub></p>

3. Agrega **MGSR** (pestaña *Motion Group*) y configúralo igual que el MGSD, con su propio tag:

   <p align="center"><img src="img/f80-seleccion-del-group-para-el-bloque.jpg" alt="Selección del grupo en el MGSR" width="760"></p>
   <p align="center"><sub><b>Figura 80.</b> Selección del grupo en el MGSR</sub></p>

   <p align="center"><img src="img/f81-nombre-de-la-variable-utilizada-en.jpg" alt="Nombre del tag del MGSR" width="760"></p>
   <p align="center"><sub><b>Figura 81.</b> Nombre del tag del MGSR</sub></p>

   <p align="center"><img src="img/f82-configuracion-del-tipo-de-dato-creado.jpg" alt="Configuración del tag del MGSR" width="760"></p>
   <p align="center"><sub><b>Figura 82.</b> Configuración del tag del MGSR</sub></p>

### 6.4 Rung 2: reinicio de fallas

1. Agrega un rung nuevo:

   <p align="center"><img src="img/f83-nuevo-escalon-para-la-implementacion-del.jpg" alt="Rung nuevo para el reinicio de fallas" width="760"></p>
   <p align="center"><sub><b>Figura 83.</b> Rung nuevo para el reinicio de fallas</sub></p>

2. Agrega un *Examine On* con `FaultResetBtn` y el bloque **MAFR** (pestaña *Motion State*):

   <p align="center"><img src="img/f84-nuevo-examine-on-relacionado-con-faultresetbtn.jpg" alt="Examine On de FaultResetBtn y bloque MAFR" width="760"></p>
   <p align="center"><sub><b>Figura 84.</b> Examine On de FaultResetBtn y bloque MAFR</sub></p>

3. Agrega un *Branch* sobre el MAFR y pon en él el bloque **MASR**:

   <p align="center"><img src="img/f85-branch-sobre-el-mafr-con-el.png" alt="Branch con MAFR y MASR" width="760"></p>
   <p align="center"><sub><b>Figura 85.</b> Branch con MAFR y MASR</sub></p>

4. En *Axis* del MAFR escoge el eje cuyas fallas se reinician. Se muestra el eje X; haz un rung igual (MAFR + MASR) para cada uno de los otros dos ejes.

   <p align="center"><img src="img/f86-seleccion-del-eje-sobre-el-que.png" alt="Selección del eje en el MAFR" width="760"></p>
   <p align="center"><sub><b>Figura 86.</b> Selección del eje en el MAFR</sub></p>

5. Crea el tag del MAFR:

   <p align="center"><img src="img/f87-nombre-de-la-variable-que-sera.png" alt="Nombre del tag del MAFR" width="760"></p>
   <p align="center"><sub><b>Figura 87.</b> Nombre del tag del MAFR</sub></p>

   <p align="center"><img src="img/f88-nueva-variable-de-tipo-motion-instruccion.png" alt="Creación del tag del MAFR" width="760"></p>
   <p align="center"><sub><b>Figura 88.</b> Creación del tag del MAFR</sub></p>

   <p align="center"><img src="img/f89-configuracion-de-variable-para-el-bloque.jpg" alt="Configuración del tag del MAFR" width="760"></p>
   <p align="center"><sub><b>Figura 89.</b> Configuración del tag del MAFR</sub></p>

6. Crea el tag del MASR:

   <p align="center"><img src="img/f90-nombre-de-variable-que-sera-usado.jpg" alt="Nombre del tag del MASR" width="760"></p>
   <p align="center"><sub><b>Figura 90.</b> Nombre del tag del MASR</sub></p>

   <p align="center"><img src="img/f91-nueva-variable-del-tipo-motion-instruccion.jpg" alt="Creación del tag del MASR" width="760"></p>
   <p align="center"><sub><b>Figura 91.</b> Creación del tag del MASR</sub></p>

> [!WARNING]
> Nunca uses el mismo tag de instrucción en dos bloques: sus bits de estado se pisan y la lógica falla de forma difícil de diagnosticar.

### 6.5 Rung 3: habilitar los servos

1. Agrega un rung con un *Examine On* de `Servo_On` (entrada física, bit 1) y el bloque **MSO** (pestaña *Motion State*):

   <p align="center"><img src="img/f92-entrada-asignada-al-boton-fisico-servo.png" alt="Examine On de Servo_On y bloque MSO" width="760"></p>
   <p align="center"><sub><b>Figura 92.</b> Examine On de Servo_On y bloque MSO</sub></p>

2. En *Axis* escoge el eje:

   <p align="center"><img src="img/f93-seleccion-del-eje-que-sera-energizado.png" alt="Selección del eje en el MSO" width="760"></p>
   <p align="center"><sub><b>Figura 93.</b> Selección del eje en el MSO</sub></p>

3. Crea su tag:

   <p align="center"><img src="img/f94-nombre-asignado-a-la-variable-usada.png" alt="Nombre del tag del MSO" width="760"></p>
   <p align="center"><sub><b>Figura 94.</b> Nombre del tag del MSO</sub></p>

   <p align="center"><img src="img/f95-configuracion-de-la-variable-de-tipo.png" alt="Configuración del tag del MSO" width="760"></p>
   <p align="center"><sub><b>Figura 95.</b> Configuración del tag del MSO</sub></p>

4. Haz lo mismo para los otros dos ejes: en dos rungs más o, mejor, con tres MSO en ramas paralelas del mismo rung, ya que un solo pulsador `Servo_On` energiza todos los servomotores.

### 6.6 Rung 4: deshabilitar los servos

1. Agrega un rung con un *Examine On* de `Servo_Off` y el bloque **MSF**:

   <p align="center"><img src="img/f96-nuevo-examine-on-relacionado-con-el.png" alt="Examine On de Servo_Off y bloque MSF" width="760"></p>
   <p align="center"><sub><b>Figura 96.</b> Examine On de Servo_Off y bloque MSF</sub></p>

2. Escoge el eje y crea su tag (se muestra el eje X; hazlo también para Y y la banda):

   <p align="center"><img src="img/f97-seleccion-del-eje-sobre-el-cual.png" alt="Selección del eje en el MSF" width="760"></p>
   <p align="center"><sub><b>Figura 97.</b> Selección del eje en el MSF</sub></p>

   <p align="center"><img src="img/f98-nombre-de-la-variable-que-sera.png" alt="Nombre del tag del MSF" width="760"></p>
   <p align="center"><sub><b>Figura 98.</b> Nombre del tag del MSF</sub></p>

   <p align="center"><img src="img/f99-creacion-de-la-nueva-variable-de.png" alt="Creación del tag del MSF" width="760"></p>
   <p align="center"><sub><b>Figura 99.</b> Creación del tag del MSF</sub></p>

### 6.7 El testigo de sistema en marcha

1. En el rung 1, agrega un *Branch* en la salida, después del contacto `START_ALL`:

   <p align="center"><img src="img/f100-branch-en-el-bloque-mgsr-de.png" alt="Branch en la salida del rung 1" width="760"></p>
   <p align="center"><sub><b>Figura 100.</b> Branch en la salida del rung 1</sub></p>

2. Pon en la rama un *Output Energize* con la salida física `Testigo`. Cada vez que se accione `START_ALL` se encienden el testigo y el MGSR al mismo tiempo. En línea se ve así:

   <p align="center"><img src="img/f101-testigo-implementado-en-paralelo-a-la.png" alt="Testigo en paralelo con el MGSR" width="760"></p>
   <p align="center"><sub><b>Figura 101.</b> Testigo en paralelo con el MGSR</sub></p>

3. Con el PAC en línea no se pueden modificar las definiciones de los tags; los tags quedan en modo de observación:

   <p align="center"><img src="img/f102-variables-en-modos-de-observacion-mientras.jpg" alt="Program Tags en línea, en modo de observación" width="760"></p>
   <p align="center"><sub><b>Figura 102.</b> Program Tags en línea, en modo de observación</sub></p>

### 6.8 Enclavamiento y testigo de parada

1. **Enclava el testigo** para que siga encendido después de soltar `START_ALL`: pon un contacto de `Testigo` en paralelo con `START_ALL`. Al accionar `START_ALL` se energiza `Testigo`, y su contacto mantiene el rung verdadero aunque `START_ALL` vuelva a 0: el testigo encendido indica que el proceso sigue activo.
2. **Ejercicio:** declara una segunda salida, `Testigo_Parada`, que se encienda con la parada (rung 0) y que impida arrancar: va como *Examine Off* en serie con `START_ALL`. No pueden estar activos la parada y el arranque al mismo tiempo.

   <p align="center"><img src="img/f103-enclavamiento-del-testigo.jpg" alt="Enclavamiento del testigo y condición de Testigo_Parada" width="760"></p>
   <p align="center"><sub><b>Figura 103.</b> Enclavamiento del testigo y condición de Testigo_Parada</sub></p>

   <p align="center"><img src="img/f104-testigo-parada-accionado-bajo-el-boton.jpg" alt="Testigo_Parada encendido por STOP_ALL" width="760"></p>
   <p align="center"><sub><b>Figura 104.</b> Testigo_Parada encendido por STOP_ALL</sub></p>

```text
 Rung 1
 |----+--] [--------+----]/[-------------+--[MGSR grupo]--|
 |    |  START_ALL  |    Testigo_Parada  |                |
 |    +--] [--------+                    +--( Testigo )---|
 |       Testigo                                          |
```

### 6.9 Resumen del programa

| Rung | Condición | Acción |
| --- | --- | --- |
| 0 | `STOP_ALL` **o** `Parada_Emergencia` accionado | MGSD y MGS (*Fast Stop*) sobre el grupo; enciende `Testigo_Parada` |
| 1 | (`START_ALL` **o** `Testigo`) **y** no `Testigo_Parada` | MGSR; enciende `Testigo` (queda enclavado) |
| 2 (uno por eje) | `FaultResetBtn` | MAFR y MASR del eje |
| 3 | `Servo_On` | MSO de los tres ejes |
| 4 | `Servo_Off` | MSF de los tres ejes |

**Mejora recomendada: tags de instrucción con un UDT.** Con tres ejes, un tag suelto por instrucción son decenas de tags. Es más ordenado crear un tipo de dato definido por el usuario (**Data Types → User-Defined → New Data Type**); la [guía 5](../guia-5-instrucciones-de-movimiento/README.md) lo hace con `Bloque_Instrucciones`. Una versión para tres ejes:

**`UDT_Mov_Eje`**

| Miembro | Tipo | Uso |
| --- | --- | --- |
| `MSO`, `MSF`, `MAFR`, `MASR`, `MAH` | MOTION_INSTRUCTION | Habilitar, deshabilitar, borrar fallas, salir de *shutdown*, home |
| `MAJ` | MOTION_INSTRUCTION[2] | Jog |
| `MAM` | MOTION_INSTRUCTION[4] | Movimientos a posición |
| `MAS` | MOTION_INSTRUCTION[4] | Paradas de eje |
| `MAG` | MOTION_INSTRUCTION[2] | Engranaje electrónico |

**`UDT_Mov_Grupo`**: `MGS`, `MGSD` y `MGSR`, cada uno `MOTION_INSTRUCTION`.

Con tags `Mov_Banda`, `Mov_X`, `Mov_Y` (tipo `UDT_Mov_Eje`) y `Mov_Grupo` (tipo `UDT_Mov_Grupo`), el MSO del eje X usa `Mov_X.MSO` y el primer MAM del eje Y, `Mov_Y.MAM[0]`.

### 6.10 Descargar y probar

1. Descarga, pasa a *Remote Run* y verifica que no hay errores.
2. Para accionar un tag interno (`STOP_ALL`, `START_ALL`, `FaultResetBtn`), pon el cursor sobre su contacto y pulsa **Ctrl+T** (*Toggle Bit*): cambia de 0 a 1 o de 1 a 0.
3. Prueba cada rung con *Toggle Bit* y con los pulsadores reales.

## 7. Predecir, observar, explicar

Mueve la banda con un jog lento de prueba a una velocidad conocida $v$ (lo programarás en la [guía 5](../guia-5-instrucciones-de-movimiento/README.md)). **Antes** de cada prueba, escribe tu predicción.

| Prueba | Predicción | Observado | Distancia de frenado medida [cm] |
| --- | --- | --- | --- |
| MGS *Programmed* | | | |
| MGS *Fast Stop* | | | |
| MGS *Fast Disable* | | | |
| MSF con el eje en movimiento | | | |
| MAS con *Change Decel* = *No* | | | |
| MAS con *Change Decel* = *Yes* y desaceleración $a$ | | | |
| Pulsador de paro de emergencia (hardware) | | | |

Para una desaceleración constante $a$, la distancia de frenado esperada es:

$$d = \frac{v^2}{2a}$$

Compárala con la que mides en la tendencia de posición.

### Fallas inyectadas

Con el monitor, provoca y resuelve:

1. Una falla de eje, por ejemplo un movimiento fuera de los *soft limits*. ¿Qué bits cambian? ¿Basta con MAFR?
2. Un *shutdown* del grupo con MGSD. ¿Qué secuencia exacta lo recupera?

## Resultados esperados

Puedes configurar las instrucciones de estado de los ejes y del grupo, y dejar los motores listos para moverse con una lógica de paradas, arranque y reinicio de fallas probada.

## Verificación

- [ ] Los tags internos y los alias están creados, con descripción y sin bits repetidos.
- [ ] Cada bloque usa su propio tag de instrucción.
- [ ] `STOP_ALL` y el pulsador de parada detienen el grupo; `START_ALL` lo rehabilita con el testigo enclavado.
- [ ] `FaultResetBtn` borra las fallas; `Servo_On` y `Servo_Off` habilitan y deshabilitan los tres ejes.
- [ ] La tabla de predicción contra observación está completa.

## Preguntas

1. ¿Por qué el pulsador de parada se cablea normalmente cerrado y se examina con XIO?
2. ¿Qué diferencia práctica hay entre MGS *Fast Stop* y *Fast Disable* en un eje vertical? (Pista: piensa en la gravedad y en un motor sin freno.)
3. Reescribe el rung 1 en texto estructurado.
4. ¿Por qué ninguna instrucción de esta guía sirve como función de seguridad certificada?

## Referencias

- PLCopen. *IEC 61131-3: a standard programming resource* ([plcopen.org](https://plcopen.org/iec-61131-3)).
- Rockwell Automation. *Logix 5000 Controllers Motion Instructions* (MOTION-RM002): MSO, MSF, MAFR, MASR, MGS, MGSD, MGSR.
- Rockwell Automation. *Studio 5000 Logix Designer Level 5: Advanced Motion Programming*, 2013.
- Grisales, V. H. *Autómatas programables*, presentación del curso, Universidad Nacional de Colombia, 2014.
