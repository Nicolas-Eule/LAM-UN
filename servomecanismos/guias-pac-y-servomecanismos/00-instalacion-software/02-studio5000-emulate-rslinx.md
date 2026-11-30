# 02 · Studio 5000, Logix Emulate y RSLinx Classic

[← Máquina virtual](01-maquina-virtual.md) · Siguiente: [OPC DA y gemelo en NX MCD →](03-opc-da-y-nx-mcd.md)

**Resultado:** un controlador emulado en la VM, el driver de comunicación configurado, un primer programa en Ladder probado y el programa base de la formadora corriendo en *Remote Run*.

Tres programas trabajan juntos y cada uno tiene un papel distinto:

```mermaid
flowchart LR
    A["Studio 5000<br/>escribe el programa"] -- "descarga por<br/>RSLinx" --> B["Logix Emulate<br/>ejecuta el programa<br/>(chasis virtual)"]
    C["RSLinx Classic<br/>driver Virtual Backplane<br/>+ servidor OPC DA"] --- B
```

- **Logix Emulate** simula un chasis con un controlador Logix 5570. El programa corre ahí como correría en un PAC real.
- **RSLinx Classic** es el software de comunicaciones de Rockwell: con el driver *Virtual Backplane* llega al chasis emulado (con el driver *Ethernet devices* llegaría a un PAC físico), y además es el servidor OPC que usa el gemelo.
- **Studio 5000 Logix Designer** es donde escribes, descargas y monitoreas el programa.

Haz las partes en orden. La parte C (primer programa) es una prueba corta de toda la cadena antes de abrir el programa de la formadora.

## A. Crear el controlador emulado en Logix Emulate

1. Abre **Studio 5000 Logix Emulate** desde el menú Inicio (si pide permisos, ábrelo como administrador):

   <p align="center"><img src="img/f19-abrir-logix-emulate.png" alt="Logix Emulate en el menú Inicio" width="520"></p>
   <p align="center"><sub><b>Figura 19.</b> Logix Emulate en el menú Inicio</sub></p>

2. Se abre el monitor del chasis. El slot 0 ya tiene una tarjeta llamada **RSLinx**: no la borres.

   <p align="center"><img src="img/f20-chasis-con-tarjeta-rslinx.png" alt="Chasis de Logix Emulate con la tarjeta RSLinx en el slot 0" width="520"></p>
   <p align="center"><sub><b>Figura 20.</b> Chasis de Logix Emulate con la tarjeta RSLinx en el slot 0</sub></p>

3. Si la VM ya tiene un controlador *Emulate 5570* en el chasis, salta al paso 7. Si no, crea un módulo: menú **Slot → Create Module**, o clic derecho sobre un slot vacío → **Create…**

   <p align="center"><img src="img/f21-crear-modulo.png" alt="Crear un módulo en un slot vacío" width="520"></p>
   <p align="center"><sub><b>Figura 21.</b> Crear un módulo en un slot vacío</sub></p>

4. En *Select Module* escoge **Emulate 5570 Controller** y el slot que ocupará (en la guía, **2**). **OK**.

   <p align="center"><img src="img/f22-emulate-5570-controller-slot-2.png" alt="Emulate 5570 Controller en el slot 2" width="520"></p>
   <p align="center"><sub><b>Figura 22.</b> Emulate 5570 Controller en el slot 2</sub></p>

   > [!IMPORTANT]
   > El slot del controlador emulado debe ser el mismo que espera el proyecto. Revísalo en Studio 5000 en **Controller Properties → General → Slot** (el valor habitual es 2, nunca 0).

5. En la siguiente ventana verifica la **revisión** del controlador y pulsa **Next**. Debe coincidir con la del proyecto que vas a descargar: la guía de comunicación del laboratorio se probó con la revisión 30 (en la captura, 32); el archivo base de la formadora está marcado como v32 (`RS32`). Compáralo en Studio 5000 en **Controller Properties → General → Revision**.

   <p align="center"><img src="img/f23-revision-del-controlador.jpg" alt="Revisión del controlador emulado" width="520"></p>
   <p align="center"><sub><b>Figura 23.</b> Revisión del controlador emulado</sub></p>

6. Deja los demás valores por defecto y pulsa **Finalizar**:

   <p align="center"><img src="img/f24-propiedades-por-defecto.png" alt="Propiedades del controlador emulado por defecto" width="460"></p>
   <p align="center"><sub><b>Figura 24.</b> Propiedades del controlador emulado por defecto</sub></p>

7. El chasis debe mostrar **RSLinx** en el slot 0 y el **Emulate 5570** en su slot:

   <p align="center"><img src="img/f25-chasis-con-emulate-5570.png" alt="Chasis con el controlador Emulate 5570" width="620"></p>
   <p align="center"><sub><b>Figura 25.</b> Chasis con el controlador Emulate 5570</sub></p>

## B. Configurar el driver en RSLinx Classic

1. Abre **RSLinx Classic**:

   <p align="center"><img src="img/f26-abrir-rslinx-classic.png" alt="RSLinx Classic en el menú Inicio" width="500"></p>
   <p align="center"><sub><b>Figura 26.</b> RSLinx Classic en el menú Inicio</sub></p>

2. **Communications → Configure Drivers…**

   <p align="center"><img src="img/f27-configure-drivers.png" alt="Menú Communications → Configure Drivers" width="560"></p>
   <p align="center"><sub><b>Figura 27.</b> Menú Communications → Configure Drivers</sub></p>

3. En *Available Driver Types* elige **Virtual Backplane (SoftLogix58xx, USB)** y pulsa **Add New…**

   <p align="center"><img src="img/f28-virtual-backplane-add-new.png" alt="Driver Virtual Backplane y botón Add New" width="600"></p>
   <p align="center"><sub><b>Figura 28.</b> Driver Virtual Backplane y botón Add New</sub></p>

4. Dale un nombre (por ejemplo `AB_VBP-1`) y **OK**; en la ventana siguiente deja la configuración por defecto y **OK**; termina con **Close**.

   <p align="center"><img src="img/f29-nombre-del-driver.png" alt="Nombre del driver y configuración por defecto" width="560"></p>
   <p align="center"><sub><b>Figura 29.</b> Nombre del driver y configuración por defecto</sub></p>

5. Abre **RSWho** (botón de la barra de herramientas) y expande el driver: debes ver el chasis virtual con RSLinx en el slot 0 y el controlador emulado en su slot.

   <p align="center"><img src="img/f30-rswho-chasis-virtual.jpg" alt="RSWho mostrando el chasis virtual" width="700"></p>
   <p align="center"><sub><b>Figura 30.</b> RSWho mostrando el chasis virtual</sub></p>

### Tema (*topic*) OPC

El servidor OPC de RSLinx publica los tags a través de un **topic** que apunta a un controlador. El gemelo de la formadora lee los tags por el topic `RS_LOGIX-OPC`.

1. **DDE/OPC → Topic Configuration…**
2. Selecciona el topic `RS_LOGIX-OPC`. Si no existe, créalo con **New** y ese nombre exacto.
3. En la pestaña *Data Source*, el topic debe apuntar al controlador **Emulate 5570** dentro del driver Virtual Backplane, en su slot.
4. **Apply** y **Done**.

> [!WARNING]
> Si recreas el controlador emulado en otro slot, el topic sigue apuntando al slot viejo y el gemelo deja de recibir datos. Cada vez que cambies el slot, vuelve a revisar el topic.

## C. Primer programa: arranque y parada en el controlador emulado

Esta prueba verifica toda la cadena (Studio 5000 → RSLinx → Logix Emulate) con un programa de tres tags, y es tu primer contacto con Ladder.

### C.1 Crear el proyecto

1. Abre **Studio 5000 como administrador** (clic derecho → *Run as administrator*):

   <p align="center"><img src="img/f31-studio-5000-como-administrador.png" alt="Studio 5000 como administrador" width="500"></p>
   <p align="center"><sub><b>Figura 31.</b> Studio 5000 como administrador</sub></p>

2. En la ventana de inicio: **New Project**:

   <p align="center"><img src="img/f32-new-project.jpg" alt="New Project en la ventana de inicio" width="520"></p>
   <p align="center"><sub><b>Figura 32.</b> New Project en la ventana de inicio</sub></p>

3. Escoge **Studio 5000 Logix Emulate Controller → Emulate 5570**, escribe un nombre y continúa:

   <p align="center"><img src="img/f33-emulate-5570-en-new-project.jpg" alt="Emulate 5570 en New Project" width="560"></p>
   <p align="center"><sub><b>Figura 33.</b> Emulate 5570 en New Project</sub></p>

4. En *Revision* pon la del controlador emulado y en *Slot* el slot donde lo creaste (2). El resto por defecto → **Finish**:

   <p align="center"><img src="img/f34-revision-y-slot-del-proyecto.jpg" alt="Revisión y slot del proyecto" width="560"></p>
   <p align="center"><sub><b>Figura 34.</b> Revisión y slot del proyecto</sub></p>

5. El proyecto queda creado; en *I/O Configuration* aparece el Emulate 5570 en su slot:

   <p align="center"><img src="img/f35-arbol-del-proyecto-emulado.jpg" alt="Árbol del proyecto con el controlador emulado" width="360"></p>
   <p align="center"><sub><b>Figura 35.</b> Árbol del proyecto con el controlador emulado</sub></p>

### C.2 Crear los tags

1. Doble clic en **Controller Tags** y abre la pestaña **Edit Tags**:

   <p align="center"><img src="img/f36-controller-tags.jpg" alt="Controller Tags y pestaña Edit Tags" width="600"></p>
   <p align="center"><sub><b>Figura 36.</b> Controller Tags y pestaña Edit Tags</sub></p>

2. Crea el tag `Parada`: en *Name* escribe `Parada` y en *Data Type* escribe `BOOL` y pulsa Enter:

   <p align="center"><img src="img/f37-tag-parada-bool.png" alt="Tag Parada de tipo BOOL" width="760"></p>
   <p align="center"><sub><b>Figura 37.</b> Tag Parada de tipo BOOL</sub></p>

3. Crea igual `Arranque` y `Motor`. Los tres deben verse así:

   <p align="center"><img src="img/f38-tags-parada-arranque-motor.png" alt="Tags Parada, Arranque y Motor" width="760"></p>
   <p align="center"><sub><b>Figura 38.</b> Tags Parada, Arranque y Motor</sub></p>

### C.3 Programar el rung

1. Doble clic en **MainRoutine**:

   <p align="center"><img src="img/f39-mainroutine-vacia.jpg" alt="MainRoutine vacía" width="760"></p>
   <p align="center"><sub><b>Figura 39.</b> MainRoutine vacía</sub></p>

2. Programa un arranque y parada con enclavamiento, como en un tablero de control de motores:

   <p align="center"><img src="img/f40-logica-arranque-parada.png" alt="Lógica de arranque y parada con enclavamiento" width="760"></p>
   <p align="center"><sub><b>Figura 40.</b> Lógica de arranque y parada con enclavamiento</sub></p>

   ```text
   |----+--] [ Arranque--+----] [ Parada----------( Motor )----|
        |                |
        +--] [ Motor-----+
   ```

   El contacto de `Motor` en paralelo con `Arranque` **enclava** la salida: la mantiene en 1 después de soltar el pulsador. `Parada` se examina con un contacto normalmente abierto (XIC) porque en una instalación real el pulsador de parada es **normalmente cerrado**: en reposo entrega 1 y al pulsarlo entrega 0. Así, un cable cortado también detiene el motor.

### C.4 Descargar al controlador emulado

1. Pulsa el botón **Who Active** (junto al cuadro de ruta):

   <p align="center"><img src="img/f41-boton-who-active.jpg" alt="Botón Who Active" width="760"></p>
   <p align="center"><sub><b>Figura 41.</b> Botón Who Active</sub></p>

2. Expande la red del chasis virtual, selecciona el **slot 2** (la CPU emulada) y pulsa **Download**:

   <p align="center"><img src="img/f42-who-active-slot-2-download.jpg" alt="Who Active: slot 2 del chasis virtual y Download" width="620"></p>
   <p align="center"><sub><b>Figura 42.</b> Who Active: slot 2 del chasis virtual y Download</sub></p>

3. Confirma **Download** en la ventana de advertencias:

   <p align="center"><img src="img/f43-ventana-download.jpg" alt="Ventana Download" width="560"></p>
   <p align="center"><sub><b>Figura 43.</b> Ventana Download</sub></p>

4. Con el selector de estado del controlador (arriba a la izquierda), escoge **Run Mode**:

   <p align="center"><img src="img/f44-cambiar-a-run-mode.jpg" alt="Selector de estado: Run Mode" width="600"></p>
   <p align="center"><sub><b>Figura 44.</b> Selector de estado: Run Mode</sub></p>

5. Confirma el cambio a *Remote Run*:

   <p align="center"><img src="img/f45-confirmar-remote-run.png" alt="Confirmar el cambio a Remote Run" width="640"></p>
   <p align="center"><sub><b>Figura 45.</b> Confirmar el cambio a Remote Run</sub></p>

### C.5 Probar

1. Clic derecho sobre `Parada` → **Toggle Bit** (o **Ctrl+T**):

   <p align="center"><img src="img/f46-toggle-bit-parada.jpg" alt="Toggle Bit sobre Parada" width="700"></p>
   <p align="center"><sub><b>Figura 46.</b> Toggle Bit sobre Parada</sub></p>

2. `Parada` queda en 1, la condición normal de un pulsador normalmente cerrado:

   <p align="center"><img src="img/f47-parada-en-1.png" alt="Parada en 1" width="760"></p>
   <p align="center"><sub><b>Figura 47.</b> Parada en 1</sub></p>

3. **Toggle Bit** sobre `Arranque`:

   <p align="center"><img src="img/f48-toggle-bit-arranque.png" alt="Toggle Bit sobre Arranque" width="640"></p>
   <p align="center"><sub><b>Figura 48.</b> Toggle Bit sobre Arranque</sub></p>

4. `Motor` se energiza:

   <p align="center"><img src="img/f49-motor-energizado.png" alt="Motor energizado" width="760"></p>
   <p align="center"><sub><b>Figura 49.</b> Motor energizado</sub></p>

5. Devuelve `Arranque` a 0 con otro **Toggle Bit**:

   <p align="center"><img src="img/f50-arranque-de-vuelta-a-0.png" alt="Arranque de vuelta a 0" width="760"></p>
   <p align="center"><sub><b>Figura 50.</b> Arranque de vuelta a 0</sub></p>

6. `Motor` sigue en 1: quedó enclavado.

   <p align="center"><img src="img/f51-motor-enclavado.png" alt="Motor enclavado" width="760"></p>
   <p align="center"><sub><b>Figura 51.</b> Motor enclavado</sub></p>

7. Pon `Parada` en 0: `Motor` se apaga.

### C.6 Salir

1. Selector de estado → **Go Offline**:

   <p align="center"><img src="img/f52-go-offline.jpg" alt="Go Offline" width="700"></p>
   <p align="center"><sub><b>Figura 52.</b> Go Offline</sub></p>

2. **File → Exit**:

   <p align="center"><img src="img/f53-file-exit.jpg" alt="File → Exit" width="600"></p>
   <p align="center"><sub><b>Figura 53.</b> File → Exit</sub></p>

3. Si ya no lo necesitas, cierra Logix Emulate:

   <p align="center"><img src="img/f54-cerrar-logix-emulate.png" alt="Cerrar Logix Emulate" width="500"></p>
   <p align="center"><sub><b>Figura 54.</b> Cerrar Logix Emulate</sub></p>

> [!TIP]
> Si en un paso no ves lo mismo que en la figura, no sigas: revisa el paso anterior o la tabla de [problemas frecuentes](04-problemas-frecuentes.md). Cada paso depende del anterior.

## D. Abrir el programa base de la formadora y ponerlo a correr

1. Con Logix Emulate y RSLinx abiertos, abre **Studio 5000 como administrador** → **Open Existing Project** → `Documentos\BOX_FORMING_CPS_CONTROL_EMULATED\BOX_FORMING_LADDER -RS32_LogixEmulate\BOX_FORMING_LADDER_RS32_logixEmulate.ACD`. Después de la primera vez aparece en *Recent Projects*:

   <p align="center"><img src="img/f55-studio-5000-proyecto-reciente.jpg" alt="Studio 5000 con el proyecto de la formadora en Recent Projects" width="560"></p>
   <p align="center"><sub><b>Figura 55.</b> Studio 5000 con el proyecto de la formadora en Recent Projects</sub></p>

2. Reconoce lo que ya trae el proyecto:

   <p align="center"><img src="img/f56-proyecto-base-io-ejes-mainprogram.jpg" alt="Proyecto base: (1) configuración de E/S, (2) los cuatro ejes virtuales, (3) MainProgram" width="760"></p>
   <p align="center"><sub><b>Figura 56.</b> Proyecto base: (1) configuración de E/S, (2) los cuatro ejes virtuales, (3) MainProgram</sub></p>

   | # | Elemento | Dónde | Contenido |
   | --- | --- | --- | --- |
   | 1 | Configuración de E/S | *I/O Configuration* | El controlador que se va a emular |
   | 2 | Ejes | *Motion Groups* | 4 ejes virtuales: banda (*conveyor*, controlada en velocidad) y ejes X, Y, Z (controlados en posición) |
   | 3 | Programa | *Tasks → MainTask → MainProgram* | Rutina `Main` y subrutinas |

3. Expande **MainProgram**: el programa está dividido en subrutinas. Las estudiarás en el [proyecto industrial](../../02-proyecto-industrial/03-programa-base-y-grafcet.md).

   <p align="center"><img src="img/f57-subrutinas-de-mainprogram.jpg" alt="Subrutinas de MainProgram" width="760"></p>
   <p align="center"><sub><b>Figura 57.</b> Subrutinas de MainProgram</sub></p>

4. **Who Active** → expande el driver Virtual Backplane → selecciona el controlador emulado → **Set Project Path** → **Download** (igual que en C.4).
5. Pasa a **Remote Run**. El estado del controlador debe verse así:

   <p align="center"><img src="img/f58-programa-corriendo-rem-run.jpg" alt="Programa base de la formadora en Remote Run" width="640"></p>
   <p align="center"><sub><b>Figura 58.</b> Programa base de la formadora en Remote Run</sub></p>

El programa base queda corriendo. Todavía no forma cajas: las rutinas de formado y retorno son tu trabajo en el proyecto industrial.

## Verificación

- [ ] Logix Emulate muestra RSLinx en el slot 0 y el Emulate 5570 en su slot.
- [ ] RSWho muestra el chasis virtual con el controlador.
- [ ] El topic `RS_LOGIX-OPC` apunta al controlador emulado.
- [ ] La prueba de arranque y parada funcionó: el motor se enclava y se apaga con la parada.
- [ ] El programa base de la formadora está en *Remote Run*.

**Siguiente:** [OPC DA y gemelo en NX MCD →](03-opc-da-y-nx-mcd.md)
