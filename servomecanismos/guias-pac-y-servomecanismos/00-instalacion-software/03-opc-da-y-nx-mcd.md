# 03 · OPC DA y gemelo digital en NX MCD

[← Studio 5000, Logix Emulate y RSLinx](02-studio5000-emulate-rslinx.md) · Siguiente: [Problemas frecuentes →](04-problemas-frecuentes.md)

**Resultado:** los tags del controlador se publican por OPC DA y el gemelo de la formadora en NX se mueve con ellos.

## Cómo se comunican

OPC (*Open Platform Communications*) es un estándar cliente–servidor para intercambiar datos entre equipos y software de automatización: el servidor tiene los datos y cualquier aplicación compatible puede leerlos o escribirlos. Aquí **RSLinx Classic es el servidor OPC DA** que expone los tags del controlador, y **NX MCD es un cliente** que lee las posiciones de los ejes y escribe las señales que nacen en el gemelo, como el sensor de caja.

```mermaid
sequenceDiagram
    participant PLC as Controlador (Emulate o PAC)
    participant OPC as RSLinx OPC Server
    participant NX as NX MCD (gemelo)
    PLC->>OPC: tags de posición de X, Y, Z
    OPC->>NX: Eje_X/Y/Z_Posicion_Actual
    NX->>NX: mueve las juntas del modelo
    NX-->>OPC: señal del sensor de caja
    OPC-->>PLC: tag de entrada del sensor
```

> [!NOTE]
> OPC DA no es determinista: el gemelo se actualiza con algunos milisegundos de retraso respecto al controlador. Por eso el gemelo **muestra** el movimiento, pero los lazos de control y las decisiones de la secuencia siempre se cierran dentro del controlador.

**NX Mechatronics Concept Designer (MCD)** es un módulo de Siemens NX que, además de modelar una máquina, simula su funcionamiento: interacción entre cuerpos, cinemática y dinámica de los componentes, sensores y actuadores. Conectado al controlador por OPC, el modelo y el controlador forman un **sistema ciberfísico**: el gemelo digital de la máquina.

## 1. Verificar los tags con OPC Test Client

Con el programa base en *Remote Run* (guía anterior):

1. Abre **OPC Test Client** desde el menú Inicio:

   <p align="center"><img src="img/f59-opc-test-client-en-inicio.png" alt="OPC Test Client en el menú Inicio" width="520"></p>
   <p align="center"><sub><b>Figura 59.</b> OPC Test Client en el menú Inicio</sub></p>

2. **File → New**: en la lista de servidores elige **RSLinx OPC Server** y pulsa **OK**.
3. En el panel izquierdo, clic derecho → **Add Group**. Ponle cualquier nombre y acepta sin cambiar parámetros.
4. En el panel derecho, clic derecho → **Add Item**. En el árbol de navegación inferior expande **RS_LOGIX-OPC → Online**: ahí están los tags del programa. Agrega:
   - `Eje_X_Posicion_Actual`
   - `Eje_Y_Posicion_Actual`
   - `Eje_Z_Posicion_Actual`

   <p align="center"><img src="img/f60-tags-en-opc-test-client.png" alt="Tags del controlador en OPC Test Client" width="600"></p>
   <p align="center"><sub><b>Figura 60.</b> Tags del controlador en OPC Test Client</sub></p>

5. Cada item debe mostrar un valor y calidad **Good**.

Si los tags no aparecen en el árbol, el problema está en RSLinx (driver o topic), no en NX: vuelve a la [guía 02](02-studio5000-emulate-rslinx.md#tema-topic-opc). Cuando verifiques, cierra OPC Test Client para no cargar el servidor.

## 2. Verificar la licencia de NX

NX toma la licencia de un servidor de la universidad. Desde una terminal de la VM (`cmd`):

```bat
ping 168.176.36.140
```

Debe responder. Si no responde, NX no abrirá el módulo MCD. Fuera del campus puede ser necesario conectarse a la red de la universidad; confírmalo con el monitor.

## 3. Abrir el gemelo y conectar las señales

1. Abre **NX** y luego `000 - CASE ERECTOR CYBER PHYSICAL SYSTEM` (en `BOX_FORMING_DIGITAL_TWIN-NX-12_V0.5`). Verifica en el *Physics Navigator* que están definidos los cuerpos, sensores, actuadores y el mapeo de señales:

   <p align="center"><img src="img/f61-interfaz-de-nx-mcd.jpg" alt="Interfaz de NX MCD: navegador físico, ventana gráfica, inicio de simulación y mapeo de señales" width="760"></p>
   <p align="center"><sub><b>Figura 61.</b> Interfaz de NX MCD: navegador físico, ventana gráfica, inicio de simulación y mapeo de señales</sub></p>

   > [!CAUTION]
   > No modifiques cuerpos, juntas, sensores ni actuadores del gemelo. Cualquier cambio altera la validación virtual. Solo vas a reconfigurar la conexión de señales.

2. Abre **Signal Mapping** <img src="img/f62-boton-signal-mapping.png" alt="Signal Mapping" height="24">. En la pestaña **OPC DA**, rompe las asignaciones existentes con la función **Break**; así se actualizan limpias en el paso 5.

   <p align="center"><img src="img/f63-signal-mapping-break.jpg" alt="Ventana Signal Mapping" width="700"></p>
   <p align="center"><sub><b>Figura 63.</b> Ventana Signal Mapping</sub></p>

3. Abre **External Signal Configuration** <img src="img/f64-boton-external-signal-configuration.png" alt="External Signal Configuration" height="24">, pestaña **OPC DA**. Elimina el servidor que aparezca con <img src="img/f65-boton-eliminar-servidor.png" alt="eliminar" height="22"> y pulsa **Add New Server** <img src="img/f66-boton-add-new-server.png" alt="Add New Server" height="22">.

   <p align="center"><img src="img/f67-external-signal-configuration.jpg" alt="External Signal Configuration, pestaña OPC DA" width="700"></p>
   <p align="center"><sub><b>Figura 67.</b> External Signal Configuration, pestaña OPC DA</sub></p>

4. Escoge **RSLinx OPC Server**, ábrelo en *Online* y selecciona las señales que el gemelo necesita: `Eje_X_Posicion_Actual`, `Eje_Y_Posicion_Actual` y `Eje_Z_Posicion_Actual`.

   <p align="center"><img src="img/f68-verificar-conexion-al-servidor.jpg" alt="Conexión al servidor RSLinx OPC Server" width="760"></p>
   <p align="center"><sub><b>Figura 68.</b> Conexión al servidor RSLinx OPC Server</sub></p>

   <p align="center"><img src="img/f69-seleccion-de-senales.png" alt="Selección de las señales de los ejes" width="700"></p>
   <p align="center"><sub><b>Figura 69.</b> Selección de las señales de los ejes</sub></p>

5. Vuelve a **Signal Mapping** y asigna cada señal de MCD a su tag del controlador. Revisa también las señales que van **de MCD hacia el controlador** (el sensor de caja) y el sentido de cada una.

   <p align="center"><img src="img/f70-asignacion-de-senales.png" alt="Lista de asignación de señales" width="700"></p>
   <p align="center"><sub><b>Figura 70.</b> Lista de asignación de señales</sub></p>

## 4. Primera corrida

1. En NX, pulsa **Play** en el panel de simulación:

   <p align="center"><img src="img/f71-panel-de-simulacion.jpg" alt="Panel de simulación de NX" width="760"></p>
   <p align="center"><sub><b>Figura 71.</b> Panel de simulación de NX</sub></p>

2. En Studio 5000, activa `START_ALL` con **Toggle Bit**.
3. La banda empieza a moverse y aparecen cajas cada cierto tiempo. El ciclo de los ejes arranca con `SENSOR_CAJA`, ligado al temporizador de la rutina `NX_Signals`. Con el programa base incompleto, los ejes X, Y y Z todavía no forman la caja: eso lo programas en el proyecto industrial.
4. Agrega las señales al **Runtime Inspector** de NX para ver sus valores durante la simulación.

> [!TIP]
> Orden de arranque que evita la mayoría de problemas: **Logix Emulate → RSLinx → Studio 5000 (descarga y Remote Run) → OPC Test Client (verificar) → NX (Play) → `START_ALL`**. Para detener, en orden inverso.

## Qué aprendiste y dónde lo vuelves a usar

| Aprendiste a… | En el proyecto industrial | En el proyecto final |
| --- | --- | --- |
| Crear un controlador emulado y descargarle un programa | Corres la formadora en Logix Emulate | Desarrollas y pruebas la etiquetadora en emulación antes de ir al PAC |
| Configurar un driver de RSLinx y un topic OPC | Topic `RS_LOGIX-OPC` al controlador emulado | Un driver *Ethernet devices* y un topic hacia el PAC de tu tablero |
| Verificar tags con OPC Test Client | Antes de cada corrida | Antes de conectar el gemelo al PAC |
| Configurar señales externas y mapearlas en NX | Gemelo de la formadora | Gemelo de la etiquetadora, con las señales que tú definas |

**Siguiente:** [Problemas frecuentes →](04-problemas-frecuentes.md) · o directamente el [proyecto industrial →](../../02-proyecto-industrial/README.md)
