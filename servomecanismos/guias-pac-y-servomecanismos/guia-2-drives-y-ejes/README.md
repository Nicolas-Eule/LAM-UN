# Guía 2 · Drives Kinetix, grupo de movimiento y ejes

[← Guía 1](../guia-1-proyecto-y-modulos-io/README.md) · [Índice de guías](../README.md) · Siguiente: [Guía 3 · Escalado y puesta en marcha →](../guia-3-escalado-y-puesta-en-marcha/README.md)

*Basada en la Guía 2, Configuración Hardware-Software II de III (mayo de 2015). Contiene todas las figuras de la guía original, en el orden del procedimiento.* Etapa 1 · Configuración de hardware y software.

## Objetivos

Al terminar esta guía podrás:

1. Reconocer el servomotor, el drive y los cables de una estación de servomecanismos, y leer la referencia del motor.
2. Declarar los tres drives Kinetix 350 en el proyecto.
3. Crear el grupo de movimiento (*Motion Group*) y los tres ejes asociados a los drives.
4. Asignar el motor correcto a cada eje desde el catálogo.
5. Descargar el proyecto al PAC, ponerlo en línea y dejarlo fuera de línea al terminar.

## Para qué te sirve

| En los proyectos del curso | En tu vida profesional |
| --- | --- |
| En el [proyecto final](../../03-proyecto-final/README.md) los tres ejes de la etiquetadora (banda, X e Y) se crean exactamente así. En el [proyecto industrial](../../02-proyecto-industrial/README.md) los ejes son virtuales, pero viven en un *Motion Group* igual al de esta guía. | Declarar un drive en la red, asociarle un motor por su referencia y crear el eje es el trabajo diario de un ingeniero de puesta en marcha. Leer la placa de un servomotor y saber qué motor elegir en el catálogo evita fallas de configuración que pueden dañar el equipo. |

## Marco teórico

### Servomotores Allen-Bradley

Rockwell Automation ofrece servomotores rotativos y lineales. Entre los rotativos están los de baja inercia VP, la serie MP (baja e inercia media, versiones para alimentos y de acero inoxidable), los de alta potencia HPK, los de inercia media F y los compactos TL. Los motores de estas familias se identifican automáticamente con el drive para verificar que la conexión motor–drive es la correcta.

<p align="center"><img src="img/f01-servomotores-mp-allen-bradley.jpg" alt="Servomotores MP-Series de Allen-Bradley" width="380"></p>
<p align="center"><sub><b>Figura 1.</b> Servomotores MP-Series de Allen-Bradley</sub></p>

Los MP-Series de baja inercia (**MPL**) son motores sin escobillas de imán permanente, compactos y de alto torque. Se usan en maquinaria de cierre, ensamble electrónico, manejo de alimentos y materiales, formado, llenado y sellado, conformado de metales, empaque y llenado volumétrico.

Los **cables Kinetix** son cables flexibles con conectores SpeedTEC DIN de conexión rápida (un cuarto de vuelta), con clasificación IP67:

<p align="center"><img src="img/f02-cables-kinetix.png" alt="Cables Kinetix" width="240"></p>
<p align="center"><sub><b>Figura 2.</b> Cables Kinetix</sub></p>

### Qué hay dentro de un servodrive

El drive es un convertidor de potencia con control: toma la red de AC, la rectifica a un bus de DC y, con un inversor de transistores IGBT conmutados por PWM, entrega al motor las corrientes que piden los lazos de control. Es lo que estudias en el **Módulo 4 · Electrónica de potencia** del curso.

```mermaid
flowchart LR
    RED["Red AC<br/>120/240 V"] --> REC["Rectificador"] --> BUS["Bus DC<br/>(condensadores)"] --> INV["Inversor IGBT<br/>con PWM"] --> MOT["Servomotor<br/>MPL"]
    CTRL["Lazos de posición,<br/>velocidad y corriente"] -- "disparo PWM" --> INV
    MOT -- "encoder" --> CTRL
    PAC["PAC por EtherNet/IP"] -- "consignas" --> CTRL
    STO["Entrada Safe Torque-Off"] -. "bloquea los disparos" .-> INV
```

### Tipos de eje en Logix

| Tipo | Qué es | Cuándo se usa |
| --- | --- | --- |
| `AXIS_CIP_DRIVE` | Eje asociado a un drive con movimiento integrado sobre EtherNet/IP | Los ejes reales de la etiquetadora |
| `AXIS_VIRTUAL` | Eje sin drive ni motor que sigue exactamente su trayectoria | Probar la lógica sin motores; maestros virtuales para sincronizar ejes; los ejes del gemelo en el proyecto industrial |

### Configuración del lazo del eje

| *Axis Configuration* | El drive controla | Ejemplo |
| --- | --- | --- |
| *Position Loop* | Posición, velocidad y torque | Ejes de posicionamiento: X, Y, banda sincronizada |
| *Velocity Loop* | Velocidad y torque | Bombas, husillos, bobinadoras sin posicionamiento |
| *Torque Loop* | Solo torque | Tensión de material, prensado |
| *Frequency Control* | Frecuencia, en lazo abierto | Motores de inducción sin realimentación |

### El grupo de movimiento

Todos los ejes de un *Motion Group* se planifican con la misma base de tiempo, el periodo de actualización del grupo (*coarse update period*). Por eso los ejes que deben coordinarse entre sí, como la banda y el eje X de la etiquetadora, van en el mismo grupo.

## Materiales

- PAC Allen-Bradley 1769-L30ERM.

  <p align="center"><img src="img/f03-segmento-del-controlador-1769-l30rm.png" alt="Controlador 1769-L30ERM" width="320"></p>
  <p align="center"><sub><b>Figura 3.</b> Controlador 1769-L30ERM</sub></p>

- Computador con Studio 5000.

  <p align="center"><img src="img/f04-software-studio-5000.png" alt="Studio 5000" width="320"></p>
  <p align="center"><sub><b>Figura 4.</b> Studio 5000</sub></p>

- Servomotor MPL-A230P-HJ72AA (*inverter duty AC servo motor*).

  <p align="center"><img src="img/f05-servomotor-mpl-a230p-hj72aa.jpg" alt="Servomotor MPL-A230P-HJ72AA" width="180"></p>
  <p align="center"><sub><b>Figura 5.</b> Servomotor MPL-A230P-HJ72AA</sub></p>

- Cable de potencia, naranja: del drive a la potencia del motor.

  <p align="center"><img src="img/f06-cable-de-potencia.jpg" alt="Cable de potencia" width="200"></p>
  <p align="center"><sub><b>Figura 6.</b> Cable de potencia</sub></p>

- Cable de realimentación, negro: de la salida DB9 del drive al encoder del motor.

  <p align="center"><img src="img/f07-cable-para-conexion-del-encoder.png" alt="Cable de realimentación (encoder)" width="210"></p>
  <p align="center"><sub><b>Figura 7.</b> Cable de realimentación (encoder)</sub></p>

- Filtro de línea con clavija industrial de tres patas, a 110 V.

  <p align="center"><img src="img/f08-pagina-5.jpg" alt="Filtro de línea" width="300"></p>
  <p align="center"><sub><b>Figura 8.</b> Filtro de línea</sub></p>

  <p align="center"><img src="img/f09-filtro-de-linea-industrial-con-entrada.jpg" alt="Filtro de línea con clavija industrial de tres patas" width="300"></p>
  <p align="center"><sub><b>Figura 9.</b> Filtro de línea con clavija industrial de tres patas</sub></p>

- Cable Ethernet del drive al switch. Puede ir a cualquier toma Ethernet de la red del laboratorio.

  <p align="center"><img src="img/f10-cable-ethernet.jpg" alt="Cable Ethernet" width="260"></p>
  <p align="center"><sub><b>Figura 10.</b> Cable Ethernet</sub></p>

- Drive Kinetix 350 2097-V31PR2-LM (4 A, 120/240 V, sin filtro, EtherNet/IP).

  <p align="center"><img src="img/f11-driver-2097-v31pr2-lm.jpg" alt="Drive Kinetix 350 2097-V31PR2-LM" width="160"></p>
  <p align="center"><sub><b>Figura 11.</b> Drive Kinetix 350 2097-V31PR2-LM</sub></p>

## Procedimiento

### 1. Verificar los drives

1. Revisa que cada drive esté conectado: alimentación, cable de motor, cable de realimentación y Ethernet.
2. Si no hay fallas, el display del drive muestra su dirección IP desplazándose; si hay una falla, muestra su código: anótalo y avisa al monitor. En la figura el drive tiene la IP 10.203.3.241 (se ven los últimos dígitos).

   <p align="center"><img src="img/f12-driver-2097-v31pr2-lm-conectado-a.jpg" alt="Display del Kinetix 350 mostrando la dirección IP" width="520"></p>
   <p align="center"><sub><b>Figura 12.</b> Display del Kinetix 350 mostrando la dirección IP</sub></p>

3. Verifica que los otros dos drives estén conectados.
4. En **Who Active** confirma por software que aparecen los tres drives en línea (en 2015: 10.203.3.241, .242 y .243).

   <p align="center"><img src="img/f13-ventana-who-active.jpg" alt="Who Active con los drives Kinetix 350 en línea" width="600"></p>
   <p align="center"><sub><b>Figura 13.</b> Who Active con los drives Kinetix 350 en línea</sub></p>

### 2. Declarar los drives en el proyecto

Se muestra el primer drive; repite el procedimiento para los otros dos.

1. En el árbol, clic derecho sobre **I/O Configuration → Ethernet**.

   <p align="center"><img src="img/f14-ethernet-en-el-arbol-de-tareas.png" alt="Nodo Ethernet en el árbol del proyecto" width="320"></p>
   <p align="center"><sub><b>Figura 14.</b> Nodo Ethernet en el árbol del proyecto</sub></p>

2. **New Module** abre *Select Module Type*. Quita las marcas de los filtros y deja solo **Motion** en *Module Type Category Filters* y **Allen-Bradley** en *Module Type Vendor Filters*. Selecciona **2097-V31PR2-LM** y pulsa **Create**.

   <p align="center"><img src="img/f15-ventana-de-select-module-type.jpg" alt="Selección del 2097-V31PR2-LM en Select Module Type" width="700"></p>
   <p align="center"><sub><b>Figura 15.</b> Selección del 2097-V31PR2-LM en Select Module Type</sub></p>

3. Se abre *New Module*:

   <p align="center"><img src="img/f16-ventana-de-new-module.jpg" alt="Ventana New Module" width="560"></p>
   <p align="center"><sub><b>Figura 16.</b> Ventana New Module</sub></p>

4. En la pestaña **General** escribe el nombre y una descripción de lo que mueve el drive:

   <p align="center"><img src="img/f17-ventana-de-new-module.png" alt="Nombre y descripción del drive" width="560"></p>
   <p align="center"><sub><b>Figura 17.</b> Nombre y descripción del drive</sub></p>

5. En **IP Address** escribe la IP que muestra el display del drive (en el ejemplo, 10.203.3.241) y pulsa **OK**.

   <p align="center"><img src="img/f18-ventana-de-new-module-finalizada.jpg" alt="New Module completo con la dirección IP" width="600"></p>
   <p align="center"><sub><b>Figura 18.</b> New Module completo con la dirección IP</sub></p>

6. El drive aparece bajo *Ethernet*:

   <p align="center"><img src="img/f19-pagina-11.jpg" alt="Drive creado en el árbol del proyecto" width="240"></p>
   <p align="center"><sub><b>Figura 19.</b> Drive creado en el árbol del proyecto</sub></p>

7. Declara los otros dos drives. Usa nombres que digan qué eje mueven:

   | Nombre (2015) | Nombre sugerido | Eje |
   | --- | --- | --- |
   | `Driver_rotacional` | `Drive_Banda` | Rotacional (banda) |
   | `Driver_eje_x` | `Drive_X` | X |
   | `Driver_eje_y` | `Drive_Y` | Y |

   <p align="center"><img src="img/f20-definicion-de-los-drivers.jpg" alt="Los tres drives declarados" width="300"></p>
   <p align="center"><sub><b>Figura 20.</b> Los tres drives declarados</sub></p>

### 3. Crear el grupo de movimiento

El grupo se puede crear desde el árbol del proyecto (o se carga con un programa que ya lo tenga). Aquí se crea desde el árbol:

1. Clic derecho sobre **Motion Groups → New Motion Group**.

   <p align="center"><img src="img/f21-creando-un-new-motion-group.jpg" alt="Menú New Motion Group" width="560"></p>
   <p align="center"><sub><b>Figura 21.</b> Menú New Motion Group</sub></p>

2. Escribe el nombre (en 2015, `group1`; sugerido, `Grupo_Etiquetadora`) y una descripción de los ejes que agrupa. Verifica **External Access: Read/Write** y pulsa **Create**.

   <p align="center"><img src="img/f22-ventana-new-tag-para-motion-group.jpg" alt="Ventana New Tag del grupo de movimiento" width="420"></p>
   <p align="center"><sub><b>Figura 22.</b> Ventana New Tag del grupo de movimiento</sub></p>

3. El grupo aparece en el árbol:

   <p align="center"><img src="img/f23-arbol-de-tareas-con-el-nuevo.png" alt="Árbol del proyecto con el nuevo grupo de movimiento" width="420"></p>
   <p align="center"><sub><b>Figura 23.</b> Árbol del proyecto con el nuevo grupo de movimiento</sub></p>

### 4. Crear los ejes

1. Clic derecho sobre el grupo → **New Axis → AXIS_CIP_DRIVE**.

   <p align="center"><img src="img/f24-adicionar-nuevo-eje-de-movimiento.png" alt="Menú New Axis con AXIS_CIP_DRIVE" width="700"></p>
   <p align="center"><sub><b>Figura 24.</b> Menú New Axis con AXIS_CIP_DRIVE</sub></p>

2. Escribe un nombre que diga qué eje es y una descripción de su función, y pulsa **Create**. En la figura se declara el eje rotacional.

   <p align="center"><img src="img/f25-adicionar-nuevo-eje-de-movimiento.png" alt="Ventana New Tag de un eje" width="400"></p>
   <p align="center"><sub><b>Figura 25.</b> Ventana New Tag de un eje</sub></p>

   <p align="center"><img src="img/f26-arbol-de-tareas-con-el-nuevo.png" alt="Árbol del proyecto con el nuevo eje" width="380"></p>
   <p align="center"><sub><b>Figura 26.</b> Árbol del proyecto con el nuevo eje</sub></p>

3. Repite para los tres ejes:

   | Eje | Nombre (2015) | Nombre sugerido |
   | --- | --- | --- |
   | Rotacional | `GPSS_rotacional` | `Eje_Banda` |
   | X | `GPSS_eje_x` | `Eje_X` |
   | Y | `GPSS_eje_y` | `Eje_Y` |

   <p align="center"><img src="img/f27-definicion-de-los-ejes.jpg" alt="Grupo de movimiento con los tres ejes" width="330"></p>
   <p align="center"><sub><b>Figura 27.</b> Grupo de movimiento con los tres ejes</sub></p>

   > [!NOTE]
   > En 2015 se pedía nombrar los ejes con las iniciales de los integrantes (`GPSS` = Grisales, Pulido, Sepúlveda, Sáenz). Unos nombres que digan qué eje es cada uno facilitan leer el programa y conectar el gemelo digital; pon los integrantes en la descripción del proyecto.

### 5. Configurar cada eje

Se muestra el eje X; repite para los otros dos.

1. Clic derecho sobre el eje → **Properties**.

   <p align="center"><img src="img/f28-opcion-propiedades-del-eje-creado.jpg" alt="Propiedades del eje desde el árbol" width="420"></p>
   <p align="center"><sub><b>Figura 28.</b> Propiedades del eje desde el árbol</sub></p>

2. Se abre **Axis Properties**:

   <p align="center"><img src="img/f29-ventana-de-propiedades-para-el-eje.png" alt="Ventana Axis Properties" width="620"></p>
   <p align="center"><sub><b>Figura 29.</b> Ventana Axis Properties</sub></p>

3. En la categoría **General**:

   | Parámetro | Valor | Por qué |
   | --- | --- | --- |
   | Axis Configuration | *Position Loop* | Los tres ejes se controlan en posición (las otras opciones son velocidad, frecuencia o torque) |
   | Feedback Configuration | *Motor Feedback* | La realimentación es el encoder del motor |
   | Application Type | *Basic* | Punto de partida; en la [guía 3](../guia-3-escalado-y-puesta-en-marcha/README.md) evaluarás *Tracking* para el eje X |
   | Loop Response | *Medium* | Compromiso entre rapidez y estabilidad; se revisa en la sintonía |
   | Motion Group | El grupo creado (`group1` o `Grupo_Etiquetadora`) | |

4. En **Associated Module**, el módulo aparece vacío:

   <p align="center"><img src="img/f30-propiedades-associated-module-del-eje-creado.png" alt="Associated Module sin drive asociado" width="700"></p>
   <p align="center"><sub><b>Figura 30.</b> Associated Module sin drive asociado</sub></p>

   Selecciona el drive del eje (en el ejemplo, `Driver_eje_x`). *Module Type* y *Power Structure* se llenan solos con los datos del drive. El Kinetix 350 maneja un solo eje (*Axis Number* 1); otros drives manejan varios. Pulsa **Apply**.

   <p align="center"><img src="img/f31-propiedades-associated-module-configurado-correctamente.jpg" alt="Associated Module configurado" width="700"></p>
   <p align="center"><sub><b>Figura 31.</b> Associated Module configurado</sub></p>

5. En la categoría **Motor** el motor aparece sin especificar:

   <p align="center"><img src="img/f32-propiedades-motor-device-specification.png" alt="Categoría Motor sin motor asignado" width="620"></p>
   <p align="center"><sub><b>Figura 32.</b> Categoría Motor sin motor asignado</sub></p>

   *Data Source* tiene dos opciones: *Nameplate Datasheet* (escribir los datos de placa) o **Catalog Number** (escoger el motor de la base de datos del software). Escoge **Catalog Number** y pulsa **Change Catalog**:

   <p align="center"><img src="img/f33-ventana-change-catalog-number.png" alt="Ventana Change Catalog Number" width="700"></p>
   <p align="center"><sub><b>Figura 33.</b> Ventana Change Catalog Number</sub></p>

6. Selecciona **MPL-A230P-Hxx2**, la entrada del catálogo que corresponde al motor MPL-A230P-HJ72AA (las "x" agrupan las variantes de eje, conector y freno). Así se lee la referencia:

   <p align="center"><img src="img/f34-ventana-change-catalog-number.png" alt="Explicación del número de catálogo de los servomotores MPL" width="560"></p>
   <p align="center"><sub><b>Figura 34.</b> Explicación del número de catálogo de los servomotores MPL</sub></p>

   | Parte de `MPL-A230P-HJ72AA` | Significado |
   | --- | --- |
   | MP | Serie MP: servomotor rotativo de imán permanente |
   | L | Baja inercia |
   | A | Clase de tensión de 200 V |
   | 2 | Tamaño de brida 2 (75 mm) |
   | 30 | Longitud del paquete magnético |
   | P | Velocidad nominal de 5000 rpm |
   | H | Encoder incremental de 2000 líneas |
   | J | Eje con chavetero |
   | 7 | Conectores circulares DIN, en ángulo recto, rotables 180° |
   | 2 | **Sin freno** |
   | A | Brida métrica IEC |
   | A | Opciones estándar de fábrica |

   > [!NOTE]
   > **Corrección a la guía de 2015.** La guía decía "A = 230 V"; según la explicación del catálogo, A corresponde a la **clase de 200 V**. Y como el motor **no tiene freno**, un eje sin par (servo deshabilitado) gira libre hasta que lo detiene la fricción.

7. Pulsa **OK**. Los filtros *Voltage*, *Family* y *Feedback Type* se dejan como están (sirven para restringir la búsqueda en aplicaciones específicas).

   <p align="center"><img src="img/f35-ventana-change-catalog-number.jpg" alt="MPL-A230P-Hxx2 seleccionado en Change Catalog Number" width="440"></p>
   <p align="center"><sub><b>Figura 35.</b> MPL-A230P-Hxx2 seleccionado en Change Catalog Number</sub></p>

8. Pulsa **Apply** en *Axis Properties*. Se cargan los datos nominales del motor. La subcategoría *Model* muestra información adicional del modelo del motor.

   <p align="center"><img src="img/f36-ventana-change-catalog-number-con-la.jpg" alt="Datos del motor cargados en Axis Properties" width="620"></p>
   <p align="center"><sub><b>Figura 36.</b> Datos del motor cargados en Axis Properties</sub></p>

   > [!TIP]
   > Revisa los datos nominales que cargó el catálogo (corriente, velocidad, torque, inercia). Son los mismos que usas en el Módulo 1 para verificar si el motor sirve para un ciclo de trabajo.

9. Pulsa **OK**. Studio 5000 avisa que el cambio afecta otros atributos y pregunta si los recalcula: responde **Sí**.

   <p align="center"><img src="img/f37-finalizacion-de-la-configuracion-del-motor.jpg" alt="Confirmación de recálculo de atributos dependientes" width="480"></p>
   <p align="center"><sub><b>Figura 37.</b> Confirmación de recálculo de atributos dependientes</sub></p>

### 6. Descargar y poner en línea

1. Ubica el selector de estado del controlador:

   <p align="center"><img src="img/f38-icono-para-descarga-del-programa-al.png" alt="Selector de estado del controlador, fuera de línea" width="560"></p>
   <p align="center"><sub><b>Figura 38.</b> Selector de estado del controlador, fuera de línea</sub></p>

2. Despliégalo y pulsa **Go Online**:

   <p align="center"><img src="img/f39-icono-para-descarga-del-programa-al.png" alt="Menú del controlador con Go Online, Upload y Download" width="440"></p>
   <p align="center"><sub><b>Figura 39.</b> Menú del controlador con Go Online, Upload y Download</sub></p>

3. La ventana *Connected To Go Online* muestra el controlador conectado y el proyecto que se va a descargar. Pulsa **Download**.

   <p align="center"><img src="img/f40-ventana-para-descarga-del-programa-al.png" alt="Ventana Connected To Go Online" width="640"></p>
   <p align="center"><sub><b>Figura 40.</b> Ventana Connected To Go Online</sub></p>

4. Como es la primera vez que se descarga este proyecto en el PAC, aparece una segunda ventana con advertencias. Léelas antes de confirmar:

   <p align="center"><img src="img/f41-segunda-ventana-para-descarga-del-programa.png" alt="Ventana Download con las advertencias de peligro" width="520"></p>
   <p align="center"><sub><b>Figura 41.</b> Ventana Download con las advertencias de peligro</sub></p>

   | Advertencia | Qué significa |
   | --- | --- |
   | *The controller is in Remote Run mode…* | El controlador pasará a *Remote Program* y dejará de ejecutar el programa actual |
   | *All active motion axes will be turned off* | Todos los ejes en movimiento se deshabilitan |
   | *This controller is the system time master* | Al descargar se pierde la referencia de tiempo; los ejes sincronizados se apagan |
   | *Unexpected hazardous motion of machinery may occur* | Equipos con configuración propia (drives) podrían no coincidir con el proyecto |

5. Confirma **Download**. El programa se descarga:

   <p align="center"><img src="img/f42-programa-siendo-descargado-al-plc.png" alt="Proyecto descargándose al PAC" width="520"></p>
   <p align="center"><sub><b>Figura 42.</b> Proyecto descargándose al PAC</sub></p>

6. Studio 5000 pregunta si vuelve a *Remote Run*: responde **Sí** solo si estás en el PAC correcto y la estación es segura.

   <p align="center"><img src="img/f43-verificacion-para-descarga-del-programa-al.jpg" alt="Pregunta para volver a Remote Run" width="520"></p>
   <p align="center"><sub><b>Figura 43.</b> Pregunta para volver a Remote Run</sub></p>

7. Verifica el estado: *Rem Run*, *Run Mode*, *Controller OK*, *Energy Storage OK* e *I/O OK* en verde.

   <p align="center"><img src="img/f44-verificacion-para-descarga-del-programa-al.png" alt="Controlador en Remote Run con indicadores en verde" width="520"></p>
   <p align="center"><sub><b>Figura 44.</b> Controlador en Remote Run con indicadores en verde</sub></p>

8. Al terminar la práctica: selector de estado → **Go Offline**.

   <p align="center"><img src="img/f45-programa-listo-para-descargar-un-nuevo.png" alt="Controlador fuera de línea" width="440"></p>
   <p align="center"><sub><b>Figura 45.</b> Controlador fuera de línea</sub></p>

> [!IMPORTANT]
> Un controlador ejecuta un solo proyecto. Si descargas el mismo proyecto que ya tiene, la ventana de advertencias del paso 4 no aparece; si descargas uno distinto, aparece y el anterior deja de ejecutarse y se reemplaza. Trabaja solo en el PAC asignado a tu equipo.

## Resultados esperados

Puedes asociar los drives al PAC, crear el grupo de movimiento y los ejes, asignar el motor correcto a cada eje y descargar el proyecto con el controlador en línea.

## Verificación

- [ ] Los tres drives aparecen en *I/O Configuration → Ethernet* con su IP y sin advertencias.
- [ ] El grupo de movimiento contiene los tres ejes, cada uno asociado a su drive.
- [ ] Cada eje tiene el motor MPL-A230P-Hxx2.
- [ ] El proyecto descargó y el controlador muestra *Controller OK* e *I/O OK*.
- [ ] Al terminar, quedaste fuera de línea.

## Preguntas

1. ¿Por qué la banda y el eje X deben estar en el mismo grupo de movimiento?
2. ¿Qué pasaría si asocias el eje X al drive de la banda? ¿Cómo lo detectarías antes de mover el motor?
3. Con la referencia del motor, ¿cuál es su velocidad nominal y qué resolución tiene su encoder en cuentas por vuelta si se cuentan los cuatro flancos de las dos señales en cuadratura?
4. ¿Qué parte del diagrama interno del drive estudias en el Módulo 4 y qué parte en el Módulo 3?

## Referencias

- Rockwell Automation. *Kinetix 350 Single-axis EtherNet/IP Servo Drives User Manual* (2097-UM002).
- Rockwell Automation. *MP-Series Low-Inertia Servo Motors Installation Instructions* (MP-IN006).
- Rockwell Automation. *Integrated Motion on the EtherNet/IP Network: Configuration and Startup* (MOTION-UM003).
- Rockwell Automation. *Kinetix On Tour: Introducción a Kinetix Integrated Motion*, 2005.
- Erickson, K. *Allen-Bradley PLCs: An Emphasis on Design and Application*, 2013.
