# Guía 1 · Proyecto en Studio 5000 y módulos de entradas y salidas

[← Guía 0](../guia-0-arquitectura-y-laboratorio/README.md) · [Índice de guías](../README.md) · Siguiente: [Guía 2 · Drives y ejes →](../guia-2-drives-y-ejes/README.md)

*Basada en la Guía 1, Configuración Hardware-Software I de III (mayo de 2015). Contiene todas las figuras de la guía original, en el orden del procedimiento.* Etapa 1 · Configuración de hardware y software.

## Objetivos

Al terminar esta guía podrás:

1. Reconocer las partes de la interfaz de Studio 5000 Logix Designer y del árbol del proyecto.
2. Crear un proyecto para el controlador 1769-L30ERM con la revisión de firmware correcta.
3. Habilitar la sincronización de tiempo que exige el control de movimiento.
4. Establecer la ruta de comunicación con el PAC de tu tablero.
5. Identificar físicamente los módulos de E/S y declararlos en el proyecto.

## Materiales

- Controlador PAC Allen-Bradley 1769-L30ERM con sus módulos de entrada y salida.

<p align="center"><img src="img/f01-pagina-3.png" alt="Controlador CompactLogix 1769-L30ERM con módulos de E/S" width="320"></p>
<p align="center"><sub><b>Figura 1.</b> Controlador CompactLogix 1769-L30ERM con módulos de E/S</sub></p>

- Computador con Studio 5000 Logix Designer (licenciado) y RSLinx Classic.

<p align="center"><img src="img/f02-pagina-3.png" alt="Studio 5000" width="320"></p>
<p align="center"><sub><b>Figura 2.</b> Studio 5000</sub></p>

## Para qué te sirve

| En los proyectos del curso | En tu vida profesional |
| --- | --- |
| Es el primer paso del [proyecto final](../../03-proyecto-final/README.md): sin un proyecto bien creado, con la revisión correcta, la sincronización de tiempo activa y las E/S declaradas, no hay ejes ni programa. En el [proyecto industrial](../../02-proyecto-industrial/README.md) el proyecto ya viene creado, pero entender su estructura te permite leerlo y completarlo. | Crear el proyecto, configurar la red y declarar el hardware es lo primero que se hace en cualquier puesta en marcha, en cualquier marca: en TIA Portal de Siemens se llama "configuración de dispositivos" y en EcoStruxure de Schneider Electric "configuración del bus". Documentar el proyecto desde el inicio es lo que permite que otro ingeniero lo mantenga años después. |

## La aplicación de ingeniería

A lo largo de las guías se configura y programa desde cero una estación que aplica pegante "al vuelo" sobre las solapas de cajas de cartón que avanzan por una banda transportadora. Tiene sensores para detectar la caja, tres servomotores, un cabezal de aplicación de pegante y la banda. El programa se escribe en Ladder (diagrama de escalera), uno de los lenguajes de la IEC 61131-3, e incluye aspectos de seguridad en el propio código.

<p align="center"><img src="img/f03-pagina-4.png" alt="Estación de aplicación de pegante con tres ejes: banda transportadora, eje que sigue a la caja y eje del cabezal" width="600"></p>
<p align="center"><sub><b>Figura 3.</b> Estación de aplicación de pegante con tres ejes: banda transportadora, eje que sigue a la caja y eje del cabezal</sub></p>

En esta guía no se mueve ningún motor: se hacen las configuraciones mínimas que **todo** proyecto de automatización necesita, sin importar la aplicación final.

## Conceptos clave

### Cómo se organiza un proyecto Logix

```mermaid
flowchart TB
    C["Controlador<br/>1769-L30ERM"] --> CT["Controller Tags<br/>(variables globales)"]
    C --> T["Tasks<br/>(cuándo se ejecuta)"]
    T --> MT["MainTask<br/>continua"]
    MT --> P["MainProgram<br/>+ Program Tags (locales)"]
    P --> R["Rutinas<br/>MainRoutine, subrutinas<br/>(Ladder, ST, FBD, SFC)"]
    C --> MG["Motion Groups<br/>ejes y su base de tiempo"]
    C --> DT["Data Types<br/>tipos predefinidos y UDT"]
    C --> IO["I/O Configuration<br/>1769 Bus (módulos locales)<br/>Ethernet (drives, otros equipos)"]
```

Un tag es una variable con nombre (por ejemplo `Motor_Banda`), no una dirección de memoria fija. Esa es una de las diferencias entre un PAC y un PLC clásico (ver [guía 0](../guia-0-arquitectura-y-laboratorio/README.md#3-plc-y-pac)).

### Versión del software y revisión del firmware

| | Qué es | Dónde se ve |
| --- | --- | --- |
| Versión de Studio 5000 | El programa instalado en el computador (por ejemplo, v32) | *Help → About* |
| Revisión de firmware | El "sistema operativo" del controlador (por ejemplo, 32.011) | *Who Active* o *Controller Properties* en línea |
| Revisión del proyecto | La que escoges al crear el proyecto | *Controller Properties → General → Revision* |

Las tres deben coincidir en el número mayor para poder descargar. Si no coinciden, no actualices el firmware por tu cuenta: consulta con el monitor.

### Sincronización de tiempo (CIP Sync)

En el movimiento integrado sobre EtherNet/IP, el PAC envía a los drives consignas de posición marcadas con tiempo. Para que esas marcas signifiquen lo mismo en todos los equipos, todos deben compartir el mismo reloj. **CIP Sync**, basado en el estándar IEEE 1588 (*Precision Time Protocol*), sincroniza los relojes y deja al controlador como referencia: el "director de orquesta". Sin esa opción activa, los ejes no funcionan.

## Procedimiento

> [!TIP]
> Cierra otras aplicaciones del computador antes de empezar; Studio 5000 consume bastantes recursos. La práctica se hace en orden: interfaz, creación del proyecto, configuración de la CPU y módulos de E/S.

### 1. Abrir Studio 5000

Hay dos formas de abrir el programa:

1. Desde el menú **Inicio → Studio 5000**.

   <p align="center"><img src="img/f04-inicio-programa.jpg" alt="Studio 5000 en el menú Inicio de Windows" width="300"></p>
   <p align="center"><sub><b>Figura 4.</b> Studio 5000 en el menú Inicio de Windows</sub></p>

2. Desde el escritorio (**Windows + M** minimiza todo): doble clic en el ícono de Studio 5000.

   <p align="center"><img src="img/f05-icono-del-programa.png" alt="Ícono de Studio 5000 en el escritorio" width="220"></p>
   <p align="center"><sub><b>Figura 5.</b> Ícono de Studio 5000 en el escritorio</sub></p>

Por cualquiera de las dos se abre la ventana de inicio:

<p align="center"><img src="img/f06-ventana-de-inicio.jpg" alt="Ventana de inicio de Studio 5000" width="480"></p>
<p align="center"><sub><b>Figura 6.</b> Ventana de inicio de Studio 5000</sub></p>

Tiene tres grupos de opciones:

- **Create:** crear un proyecto nuevo, importarlo o crearlo a partir de un ejemplo.

  <p align="center"><img src="img/f07-creacion-de-proyecto.png" alt="Opciones de Create" width="220"></p>
  <p align="center"><sub><b>Figura 7.</b> Opciones de Create</sub></p>

- **Open:** abrir un proyecto existente o un ejemplo, o cargar (*upload*) el programa que tiene un controlador.

  <p align="center"><img src="img/f08-abrir-un-proyecto.png" alt="Opciones de Open" width="220"></p>
  <p align="center"><sub><b>Figura 8.</b> Opciones de Open</sub></p>

- **Explore:** ayuda, notas de la versión e información del software y del fabricante.

  <p align="center"><img src="img/f09-explorar.png" alt="Opciones de Explore" width="220"></p>
  <p align="center"><sub><b>Figura 9.</b> Opciones de Explore</sub></p>

### 2. Crear el proyecto

1. En la ventana de inicio, **Create → New Project**.

   <p align="center"><img src="img/f10-nuevo-proyecto.jpg" alt="Ventana New Project" width="560"></p>
   <p align="center"><sub><b>Figura 10.</b> Ventana New Project</sub></p>

2. Busca la familia **CompactLogix 5370 Controller**, selecciona **1769-L30ERM** y escribe un nombre de proyecto que no exista ya en la carpeta (si existe, el software avisa). Pulsa **Next**.

   <p align="center"><img src="img/f11-seleccion-del-controlador.jpg" alt="Selección del controlador 1769-L30ERM y nombre del proyecto" width="560"></p>
   <p align="center"><sub><b>Figura 11.</b> Selección del controlador 1769-L30ERM y nombre del proyecto</sub></p>

3. **Revision:** la del firmware del PAC de tu tablero.

   <p align="center"><img src="img/f12-seleccion-de-firmware.jpg" alt="Selección de la revisión de firmware" width="560"></p>
   <p align="center"><sub><b>Figura 12.</b> Selección de la revisión de firmware</sub></p>

   > [!NOTE]
   > **Actualización respecto a 2015.** La guía original indicaba que los controladores tenían firmware 23 y que Studio 5000 solo permitía 21 o 23. Eso cambió: la guía de 2023 muestra los PAC con firmware 30.11. Confirma la revisión actual con el monitor o en *Who Active* (paso 5).

4. **Security Authority:** *No Protection*. Las otras opciones se usan solo en proyectos que requieren autenticación con FactoryTalk Security.

   <p align="center"><img src="img/f13-security-authority.jpg" alt="Security Authority en No Protection" width="560"></p>
   <p align="center"><sub><b>Figura 13.</b> Security Authority en No Protection</sub></p>

5. **Description:** documenta el proyecto en el recuadro señalado (máquina, equipo, integrantes, fecha, propósito) y pulsa **Finish**. Un proyecto documentado es el que otro programador puede corregir o entender después.

   <p align="center"><img src="img/f14-descripcion-del-programa.png" alt="Cuadro de descripción del proyecto" width="560"></p>
   <p align="center"><sub><b>Figura 14.</b> Cuadro de descripción del proyecto</sub></p>

6. Espera a que el proyecto se cree. Si todo salió bien, verás Logix Designer con tu proyecto abierto:

   <p align="center"><img src="img/f15-inicio-correcto-de-studio-5000.jpg" alt="Inicio correcto de Studio 5000 Logix Designer" width="520"></p>
   <p align="center"><sub><b>Figura 15.</b> Inicio correcto de Studio 5000 Logix Designer</sub></p>

### 3. Reconocer la interfaz

<p align="center"><img src="img/f16-elementos-de-la-interfaz.jpg" alt="Elementos de la interfaz de Logix Designer, numerados" width="760"></p>
<p align="center"><sub><b>Figura 16.</b> Elementos de la interfaz de Logix Designer, numerados</sub></p>

| # | Elemento | Para qué sirve |
| --- | --- | --- |
| 1 | Barra de título | Nombre del proyecto, controlador y revisión |
| 2 | Barra de menú | Todas las funciones del programa |
| 3 | Cuadro de ruta (*Path*) | Con qué controlador te comunicas |
| 4 | Estado del controlador | *Offline/Online*, modo (*Program/Run*), forzados, ediciones; indicadores RUN, OK, I/O |
| 5 | Barra de instrucciones | Instrucciones de programación agrupadas por pestañas (*Favorites, Bit, Timer/Counter, Motion…*) |
| 6 | Árbol del proyecto (*Controller Organizer*) | Controller Tags, Tasks, Motion Groups, Data Types, I/O Configuration |
| 7 | Área de trabajo | Programación, tags, propiedades |
| 8 | Barra de estado | Ayuda contextual |

El árbol del proyecto contiene todas las configuraciones del controlador:

<p align="center"><img src="img/f17-arbol-del-proyecto.jpg" alt="Árbol del proyecto (Controller Organizer)" width="300"></p>
<p align="center"><sub><b>Figura 17.</b> Árbol del proyecto (Controller Organizer)</sub></p>

### 4. Habilitar la sincronización de tiempo

Para el control de movimiento no basta con una comunicación estable: el controlador y los drives deben compartir la misma base de tiempo, con el controlador como referencia.

1. Abre **Controller Properties** por cualquiera de dos caminos:
   - con el botón de propiedades del controlador, junto al estado del controlador;

     <p align="center"><img src="img/f18-boton-de-propiedades-de-controlador.png" alt="Botón de propiedades del controlador" width="120"></p>
     <p align="center"><sub><b>Figura 18.</b> Botón de propiedades del controlador</sub></p>

   - o en el árbol: **I/O Configuration → 1769 Bus**, clic derecho sobre `[0] 1769-L30ERM <nombre del proyecto>` → **Properties**.

   <p align="center"><img src="img/f19-propiedades-del-controlador.jpg" alt="Los dos caminos para abrir las propiedades del controlador" width="460"></p>
   <p align="center"><sub><b>Figura 19.</b> Los dos caminos para abrir las propiedades del controlador</sub></p>

2. Se abre la ventana de propiedades del controlador:

   <p align="center"><img src="img/f20-ventana-de-propiedades-del-controlador.jpg" alt="Ventana Controller Properties, pestaña General" width="560"></p>
   <p align="center"><sub><b>Figura 20.</b> Ventana Controller Properties, pestaña General</sub></p>

3. En la pestaña **Date/Time** verifica que **Enable Time Synchronization** esté marcado y pulsa **Aceptar**.

   <p align="center"><img src="img/f21-date-time.jpg" alt="Pestaña Date/Time con Enable Time Synchronization" width="560"></p>
   <p align="center"><sub><b>Figura 21.</b> Pestaña Date/Time con Enable Time Synchronization</sub></p>

### 5. Establecer la ruta de comunicación

A través de la red se llega a todos los controladores, terminales HMI y módulos del laboratorio.

1. Pulsa el botón del cuadro de ruta (elemento 3 de la interfaz):

   <p align="center"><img src="img/f22-boton-cuadro-de-trayectoria.png" alt="Botón del cuadro de ruta (Who Active)" width="110"></p>
   <p align="center"><sub><b>Figura 22.</b> Botón del cuadro de ruta (Who Active)</sub></p>

2. Se abre la ventana **Who Active**:

   <p align="center"><img src="img/f23-who-active.png" alt="Ventana Who Active" width="560"></p>
   <p align="center"><sub><b>Figura 23.</b> Ventana Who Active</sub></p>

3. Expande (+) el driver EtherNet/IP del laboratorio (en 2015, `Lab_UNAL, Ethernet`). Verás los dispositivos de la red: en 2015 había dos terminales PanelView Plus 6 1000 y ocho PAC 1769-L30ERM, con direcciones de 10.203.3.246 a 10.203.3.253. Una **X roja** indica un dispositivo que no responde; en la captura, los tres primeros son drives Kinetix 350 que estaban apagados.

   <p align="center"><img src="img/f24-dispositivos-de-la-red.jpg" alt="Dispositivos de la red del laboratorio en Who Active" width="700"></p>
   <p align="center"><sub><b>Figura 24.</b> Dispositivos de la red del laboratorio en Who Active</sub></p>

   Hoy cada tablero tiene rotulado su número de PAC y su dirección IP: selecciona la de **tu** tablero (en el ejemplo, 10.203.3.249).

4. *Path in Project* aparece como `<none>`. Pulsa **Set Project Path** para asociar el proyecto a ese controlador (solo hace falta la primera vez). El campo debe mostrar la ruta, por ejemplo `Lab_UNAL\10.203.3.249`.

   <p align="center"><img src="img/f25-path-asignado.jpg" alt="Path in Project asignado al PAC" width="700"></p>
   <p align="center"><sub><b>Figura 25.</b> Path in Project asignado al PAC</sub></p>

### 6. Identificar los módulos de E/S

Antes de configurarlos en el software, reconoce los módulos en el tablero:

<p align="center"><img src="img/f26-modulos.jpg" alt="Módulos del tablero numerados" width="640"></p>
<p align="center"><sub><b>Figura 26.</b> Módulos del tablero numerados</sub></p>

| # | Módulo | Color de etiqueta | Referencia |
| --- | --- | --- | --- |
| 1 | Controlador | — | 1769-L30ERM |
| 2 | Escáner DeviceNet | — | Red de campo alterna |
| 3 | Entradas análogas | Café | 1769-IF4I |
| 4 | Salidas análogas | Amarillo | 1769-OF4 |
| 5 | Entradas digitales | Azul | 1769-IQ16 |
| 6 | Salidas digitales | Naranja | 1769-OW8 |

La referencia de cada módulo está bajo su tapa frontal:

<table>
  <tr>
    <td align="center" width="25%">

<p align="center"><img src="img/f27-entradas-analogicas-cafe-ref-1769-if41.jpg" alt="Entradas análogas, etiqueta café, 1769-IF4I" width="150"></p>
<p align="center"><sub><b>Figura 27.</b> Entradas análogas, etiqueta café, 1769-IF4I</sub></p>

</td>
    <td align="center" width="25%">

<p align="center"><img src="img/f28-salidas-analogicas-amarillo-ref-1769-of4.jpg" alt="Salidas análogas, etiqueta amarilla, 1769-OF4" width="150"></p>
<p align="center"><sub><b>Figura 28.</b> Salidas análogas, etiqueta amarilla, 1769-OF4</sub></p>

</td>
    <td align="center" width="25%">

<p align="center"><img src="img/f29-entradas-digitales-azul-ref-1769-iq16.jpg" alt="Entradas digitales, etiqueta azul, 1769-IQ16" width="150"></p>
<p align="center"><sub><b>Figura 29.</b> Entradas digitales, etiqueta azul, 1769-IQ16</sub></p>

</td>
    <td align="center" width="25%">

<p align="center"><img src="img/f30-salidas-digitales-naranja-ref-1769-ow8.jpg" alt="Salidas digitales, etiqueta naranja, 1769-OW8" width="150"></p>
<p align="center"><sub><b>Figura 30.</b> Salidas digitales, etiqueta naranja, 1769-OW8</sub></p>

</td>
  </tr>
</table>

> [!IMPORTANT]
> Los slots se cuentan de izquierda a derecha **sin contar la fuente**. Con esta distribución, las entradas digitales quedan en el slot 4 y las salidas digitales en el slot 5. Confirma la referencia de cada módulo levantando su tapa: la guía de 2015 escribe "1769-IF41" para las entradas análogas, que corresponde a la referencia 1769-IF4I.

¿Qué significan las referencias?

| Referencia | Qué es | Detalle útil |
| --- | --- | --- |
| 1769-IQ16 | 16 entradas digitales de 24 V DC, *sink/source* | El común del módulo define si los sensores deben ser PNP o NPN |
| 1769-OW8 | 8 salidas digitales a relé, AC/DC | Aisladas y versátiles, pero más lentas y con vida mecánica limitada; no sirven para conmutar rápido |
| 1769-IF4I / 1769-OF4 | 4 entradas / 4 salidas análogas | Señales de 4–20 mA o 0–10 V de sensores y variadores |

### 7. Declarar los módulos en el proyecto

1. En el árbol, expande **I/O Configuration**, clic derecho sobre **1769 Bus** → **New Module**.

   <p align="center"><img src="img/f31-nuevo-modulo.png" alt="New Module sobre 1769 Bus" width="300"></p>
   <p align="center"><sub><b>Figura 31.</b> New Module sobre 1769 Bus</sub></p>

2. Se abre **Select Module Type**:

   <p align="center"><img src="img/f32-seleccion-del-tipo-de-modulo.jpg" alt="Ventana Select Module Type" width="700"></p>
   <p align="center"><sub><b>Figura 32.</b> Ventana Select Module Type</sub></p>

3. Abre la pestaña **Catalog**:

   <p align="center"><img src="img/f33-catalogos.jpg" alt="Pestaña Catalog" width="700"></p>
   <p align="center"><sub><b>Figura 33.</b> Pestaña Catalog</sub></p>

4. Pulsa **Show Filters**:

   <p align="center"><img src="img/f34-seleccion-del-catalogo.jpg" alt="Filtros de tipo de módulo y de fabricante" width="700"></p>
   <p align="center"><sub><b>Figura 34.</b> Filtros de tipo de módulo y de fabricante</sub></p>

5. Quita todas las marcas de *Module Type Category Filters* y *Module Type Vendor Filters*. Marca **Digital** en el primero y **Allen-Bradley** en el segundo. Busca y selecciona **1769-IQ16** (el módulo de entradas digitales) y pulsa **Create**.

   <p align="center"><img src="img/f35-creacion-de-nuevo-modulo.jpg" alt="Selección del 1769-IQ16 en el catálogo" width="700"></p>
   <p align="center"><sub><b>Figura 35.</b> Selección del 1769-IQ16 en el catálogo</sub></p>

6. En **Module Properties** escribe el nombre, una descripción y el slot, y pulsa **OK**:

   | Campo | Entradas digitales | Salidas digitales |
   | --- | --- | --- |
   | Catalog Number | 1769-IQ16 | 1769-OW8 |
   | Name | `Ent_Dig` (o `Entradas_Digitales`) | `Sal_Dig` (o `Salidas_Digitales`) |
   | Description | Entradas digitales del sistema | Salidas digitales del sistema |
   | Slot | 4 | 5 |
   | Etiqueta | Azul | Naranja |

   <p align="center"><img src="img/f36-modulo-de-entrada-digital.png" alt="Propiedades del módulo de entradas digitales 1769-IQ16 en el slot 4" width="560"></p>
   <p align="center"><sub><b>Figura 36.</b> Propiedades del módulo de entradas digitales 1769-IQ16 en el slot 4</sub></p>

7. De vuelta en *Select Module Type*, crea el módulo de salidas digitales **1769-OW8** en el slot 5:

   <p align="center"><img src="img/f37-modulo-de-salida-digital.png" alt="Propiedades del módulo de salidas digitales 1769-OW8 en el slot 5" width="560"></p>
   <p align="center"><sub><b>Figura 37.</b> Propiedades del módulo de salidas digitales 1769-OW8 en el slot 5</sub></p>

8. Cierra *Select Module Type*.

Studio 5000 crea automáticamente los tags de cada módulo. Las entradas del slot 4 se leen como `Local:4:I.Data.0` a `Local:4:I.Data.15` y las salidas del slot 5 se escriben en `Local:5:O.Data.0` a `Local:5:O.Data.7`. En la [guía 4](../guia-4-lenguajes-tags-y-estados-del-eje/README.md) les darás nombres con *alias*.

## Resultados esperados

Puedes crear un proyecto en Studio 5000, asociarlo a tu PAC por la red del laboratorio e identificar y declarar los módulos de entradas y salidas digitales del 1769-L30ERM.

## Verificación

- [ ] El proyecto tiene la revisión del PAC de tu tablero y una descripción completa.
- [ ] *Enable Time Synchronization* está activo.
- [ ] *Path in Project* apunta a la IP de tu PAC.
- [ ] Los módulos 1769-IQ16 (slot 4) y 1769-OW8 (slot 5) aparecen en *I/O Configuration*.
- [ ] Puedes explicar para qué sirve cada elemento del árbol del proyecto.

## Preguntas

1. ¿Qué pasaría con el movimiento de los ejes si la sincronización de tiempo estuviera desactivada?
2. ¿Por qué conviene que el pulsador de parada esté cableado a una entrada como contacto normalmente cerrado?
3. Si tu sensor es PNP, ¿cómo debe quedar conectado el común del 1769-IQ16?
4. ¿Por qué una salida a relé no es adecuada para enviar pulsos rápidos a un actuador?

## Referencias

- Rockwell Automation. *Kinetix On Tour: Introducción a la Kinetix Integrated Motion*, 2005.
- Erickson, K. *Allen-Bradley PLCs: An Emphasis on Design and Application*, 2013.
- Rockwell Automation. *Studio 5000, entorno de diseño e ingeniería de automatización* (9324-PP006), 2012.
- Rockwell Automation. *CompactLogix 5370 Controllers Specifications*, 2013, y *CompactLogix 5370 Controllers User Manual* (1769-UM021).
