# Guía 3 · Escalado, límites, pruebas de conexión y sintonía de los ejes

[← Guía 2](../guia-2-drives-y-ejes/README.md) · [Índice de guías](../README.md) · Siguiente: [Guía 4 · Lenguajes, tags y estados del eje →](../guia-4-lenguajes-tags-y-estados-del-eje/README.md)

*Basada en la Guía 3, Configuración Hardware-Software III de III (junio de 2015). Contiene todas las figuras de la guía original, en el orden del procedimiento.* Etapa 1 · Configuración de hardware y software.

> [!WARNING]
> En esta guía los motores se mueven. Completa antes la [lista de chequeo de seguridad](../../03-proyecto-final/01-seguridad-y-reglas.md#puerta-de-seguridad-lista-de-chequeo-antes-de-mover-un-servo-real) con el monitor.

## Objetivos

Al terminar esta guía podrás:

1. Escalar cada eje para trabajar en unidades de ingeniería (cm) a partir de su transmisión mecánica.
2. Definir el modo de recorrido y los límites blandos (*soft travel limits*) de cada eje.
3. Ejecutar las pruebas de conexión (*hookup tests*) y fijar la polaridad del eje.
4. Sintonizar automáticamente los lazos del eje y explicar qué cambia con el tipo de aplicación, la respuesta del lazo y el acople de la carga.

## Para qué te sirve

| En los proyectos del curso | En tu vida profesional |
| --- | --- |
| En el [proyecto final](../../03-proyecto-final/README.md) el escalado define que 1 cm en el PAC sea 1 cm en el gemelo; la polaridad, que el servo y el gemelo se muevan hacia el mismo lado; y la sintonía, cuánto se atrasa el eje X respecto a la caja. Conecta directamente con la sintonía PID y el feedforward del Módulo 3. | Escalar, limitar, probar conexiones y sintonizar es la puesta en marcha de cualquier eje servo, en cualquier marca. Un escalado mal hecho produce una máquina que "funciona" con números sin sentido físico; un límite mal puesto, un choque mecánico. Saber leer las ganancias que entrega un *autotune* te permite corregir a mano cuando la máquina real no se comporta como la prueba. |

## Marco teórico

Antes de sintonizar, el diseñador debe saber cómo va a operar la aplicación: su área de trabajo, sus límites y las unidades de ingeniería con las que quiere programar. Esos valores son propios de cada máquina.

Después, cada eje necesita los parámetros (la sintonía) de su controlador en sus condiciones reales de operación. Sintonizar a mano puede ser largo y tedioso; por eso los fabricantes incluyen algoritmos de **autosintonía** (*autotuning*). Studio 5000 permite sintonizar el lazo en pocos pasos y escoger entre varios tipos de sintonía según la aplicación. Un controlador bien sintonizado consume menos energía y da un movimiento de mejor calidad.

### De cuentas del encoder a centímetros

```mermaid
flowchart LR
    ENC["Encoder<br/>cuentas"] -- "resolución del<br/>encoder" --> REV["Revoluciones<br/>del motor"]
    REV -- "relación de<br/>transmisión i" --> OUT["Revoluciones de<br/>la salida"]
    OUT -- "mecanismo:<br/>π·D o paso p" --> CM["Unidades de<br/>ingeniería (cm)"]
```

El controlador hace estas conversiones por ti si le das la mecánica correcta. A partir de ahí, todas las instrucciones de movimiento hablan en cm, cm/s y cm/s².

| Transmisión | *Load Type* en Studio 5000 | Avance por revolución del motor |
| --- | --- | --- |
| Rodillo o polea de diámetro $D$ | *Linear Actuator → Belt and Pulley* (o *Rack and Pinion*, *Chain and Sprocket*) | $\dfrac{\pi D}{i}$ |
| Tornillo de paso $p$ | *Linear Actuator → Screw* | $\dfrac{p}{i}$ |
| Rotación sin conversión a lineal | *Rotary Transmission* (o *Direct Coupled Rotary* si $i = 1$) | $\dfrac{360°}{i}$ |

donde $i$ es la relación de reducción: vueltas del motor por cada vuelta de la salida. Es la misma relación que usas en el Módulo 1 para la carga reflejada, $J_{ref} = J_{carga}/i^2$.

### Error de seguimiento y feedforward

El **error de seguimiento** es la diferencia entre la posición que el controlador ordena y la que el eje tiene. Con solo un lazo de posición proporcional, el eje necesita error para moverse: a mayor velocidad, mayor error. El *feedforward* de velocidad le entrega al lazo, por adelantado, la velocidad que la trayectoria necesita, y el error cae casi a cero.

<p align="center"><img src="img/feedforward-error-de-seguimiento.png" alt="Simulación: con feedforward de velocidad el error de seguimiento cae de unos 5 mm a menos de 0,2 mm en un movimiento de 10 cm en 1 s" width="80%"></p>
<p align="center"><sub>Simulación ilustrativa con un modelo simplificado (lazo de posición proporcional con K<sub>p</sub> = 30 s⁻¹ sobre un lazo de velocidad de primer orden con τ = 10 ms). No son datos del laboratorio; en la <a href="../guia-5-instrucciones-de-movimiento/README.md">guía 5</a> mides el error real.</sub></p>

Sin feedforward, el error en la meseta es aproximadamente $e \approx v / K_p$: con 15 cm/s y $K_p = 30\ \text{s}^{-1}$, unos 5 mm. Por eso el eje X de la etiquetadora, que debe **seguir** a la banda, se beneficia de una aplicación tipo *Tracking*, que activa los feedforward.

## Materiales

- PAC Allen-Bradley 1769-L30ERM y computador con Studio 5000.

  <p align="center"><img src="img/f01-segmento-del-controlador-1769-l30rm.png" alt="Controlador 1769-L30ERM" width="320"></p>
  <p align="center"><sub><b>Figura 1.</b> Controlador 1769-L30ERM</sub></p>

  <p align="center"><img src="img/f02-software-studio-5000.jpg" alt="Studio 5000" width="320"></p>
  <p align="center"><sub><b>Figura 2.</b> Studio 5000</sub></p>

- Por cada eje: servomotor MPL-A230P-HJ72AA, cable de potencia (naranja), cable de realimentación (negro), filtro de línea a 110 V, cable Ethernet al switch y drive Kinetix 350 2097-V31PR2-LM.

<table>
  <tr>
    <td align="center">

<p align="center"><img src="img/f03-servomotor-mpl-a230p-hj72aa.jpg" alt="Servomotor MPL-A230P-HJ72AA" width="130"></p>
<p align="center"><sub><b>Figura 3.</b> Servomotor MPL-A230P-HJ72AA</sub></p>

</td>
    <td align="center">

<p align="center"><img src="img/f04-cable-de-potencia.jpg" alt="Cable de potencia" width="150"></p>
<p align="center"><sub><b>Figura 4.</b> Cable de potencia</sub></p>

</td>
    <td align="center">

<p align="center"><img src="img/f05-cable-para-conexion-del-encoder.png" alt="Cable de realimentación (encoder)" width="170"></p>
<p align="center"><sub><b>Figura 5.</b> Cable de realimentación (encoder)</sub></p>

</td>
  </tr>
  <tr>
    <td align="center">

<p align="center"><img src="img/f06-pagina-4.jpg" alt="Filtro de línea" width="210"></p>
<p align="center"><sub><b>Figura 6.</b> Filtro de línea</sub></p>

</td>
    <td align="center">

<p align="center"><img src="img/f07-filtro-de-linea-industrial-con-entrada.jpg" alt="Filtro de línea con clavija industrial de tres patas" width="210"></p>
<p align="center"><sub><b>Figura 7.</b> Filtro de línea con clavija industrial de tres patas</sub></p>

</td>
    <td align="center">

<p align="center"><img src="img/f08-cable-ethernet.jpg" alt="Cable Ethernet" width="190"></p>
<p align="center"><sub><b>Figura 8.</b> Cable Ethernet</sub></p>

</td>
  </tr>
</table>

<p align="center"><img src="img/f09-driver-2097-v31pr2-lm.jpg" alt="Drive Kinetix 350 2097-V31PR2-LM" width="150"></p>
<p align="center"><sub><b>Figura 9.</b> Drive Kinetix 350 2097-V31PR2-LM</sub></p>

## Procedimiento

Parte del proyecto de la [guía 2](../guia-2-drives-y-ejes/README.md). Los tres drives deben estar conectados con sus motores: verifícalo con el botón **Who Active**, que debe mostrar los tres Kinetix 350 y la IP de tu PAC.

<p align="center"><img src="img/f10-who-active.png" alt="Botón Who Active" width="110"></p>
<p align="center"><sub><b>Figura 10.</b> Botón Who Active</sub></p>

Se muestra el procedimiento para un eje; **repítelo para los tres**. Todo se hace en **Axis Properties** (clic derecho sobre el eje → *Properties*), como en la guía 2.

### 1. Escalado (*Scaling*)

El escalado permite programar distancias lineales (cm) en lugar de revoluciones del motor.

1. En el árbol: **Motion Groups → grupo → eje**, clic derecho → **Properties → Scaling**.

   <p align="center"><img src="img/f11-dimensionamiento.jpg" alt="Categoría Scaling de Axis Properties" width="700"></p>
   <p align="center"><sub><b>Figura 11.</b> Categoría Scaling de Axis Properties</sub></p>

2. **Load Type** dice qué tipo de carga mueve el eje. Studio 5000 ajusta los parámetros según la carga elegida:

   - ***Direct Coupled Rotary***: el motor acoplado directamente a la carga (la figura anterior).
   - ***Rotary Transmission***: con reductor. En *Ratio I:O* se escribe la relación; por ejemplo, si el motor da 10 vueltas por cada vuelta de la carga, 10 en la primera casilla y 1 en *Rev* (10:1). La figura muestra una transmisión sin reducción (1:1).

     <p align="center"><img src="img/f12-transmision-rotatoria.jpg" alt="Rotary Transmission" width="700"></p>
     <p align="center"><sub><b>Figura 12.</b> Rotary Transmission</sub></p>

   - ***Linear Actuator***: un mecanismo convierte la rotación del motor en movimiento lineal. Con *Type* = *(none)*, la conversión se hace con el diámetro del eje de rotación (*Diameter*):

     <p align="center"><img src="img/f13-sin-actuador.jpg" alt="Linear Actuator sin actuador definido" width="700"></p>
     <p align="center"><sub><b>Figura 13.</b> Linear Actuator sin actuador definido</sub></p>

     Con *Type* = ***Screw*** (tornillo), se define el avance del tornillo en *Lead*:

     <p align="center"><img src="img/f14-tornillo-sinfin.jpg" alt="Linear Actuator tipo Screw" width="700"></p>
     <p align="center"><sub><b>Figura 14.</b> Linear Actuator tipo Screw</sub></p>

     Con *Type* = ***Belt and Pulley*** (correa y polea), se define el diámetro de la polea en *Diameter*:

     <p align="center"><img src="img/f15-polea-correa.jpg" alt="Linear Actuator tipo Belt and Pulley" width="700"></p>
     <p align="center"><sub><b>Figura 15.</b> Linear Actuator tipo Belt and Pulley</sub></p>

     *Chain and Sprocket* (cadena y piñón) y *Rack and Pinion* (piñón y cremallera) se configuran igual, con el diámetro del piñón:

     <p align="center"><img src="img/f16-pinon-cadena.jpg" alt="Linear Actuator tipo Chain and Sprocket" width="700"></p>
     <p align="center"><sub><b>Figura 16.</b> Linear Actuator tipo Chain and Sprocket</sub></p>

     <p align="center"><img src="img/f17-pinon-cremallera.jpg" alt="Linear Actuator tipo Rack and Pinion" width="700"></p>
     <p align="center"><sub><b>Figura 17.</b> Linear Actuator tipo Rack and Pinion</sub></p>

   Escoge el *Load Type* que corresponde a la mecánica real de cada eje: el escalado cambia según esa elección.

3. En **Scaling → Units** cambia *Position Units* a **cm** y escribe cuántos cm avanza la carga por revolución del motor. Pulsa **Apply**.

   <p align="center"><img src="img/f18-unidades.jpg" alt="Unidades de posición y relación de escalado" width="700"></p>
   <p align="center"><sub><b>Figura 18.</b> Unidades de posición y relación de escalado</sub></p>

4. Si aparece la pregunta de recalcular atributos dependientes, responde **Sí**.

   <p align="center"><img src="img/f19-cambio-de-dimensionamiento.png" alt="Confirmación del cambio de escalado" width="520"></p>
   <p align="center"><sub><b>Figura 19.</b> Confirmación del cambio de escalado</sub></p>

> [!NOTE]
> **Corrección a la guía de 2015.** La guía original usaba *Direct Coupled Rotary* con "1 cm por 1 revolución" en los tres ejes. Ese valor no corresponde a ningún mecanismo: con él, las velocidades y aceleraciones no tienen significado físico y la relación de engranaje de la guía 6 quedó mal calculada. El escalado debe salir del rodillo, la polea o el tornillo de la máquina, con la tabla del marco teórico. En la etiquetadora, la mecánica la define el modelo del gemelo digital.

### 2. Recorrido y límites blandos (*Travel*)

En la misma categoría, sección **Travel**:

- Si la carga no tiene límite (gira indefinidamente), *Mode* = **Unlimited**.
- Si el recorrido es limitado, *Mode* = **Limited**, con el recorrido en *Range*, y por seguridad activa **Soft Travel Limits** (*Maximum Positive* y *Maximum Negative*): son los topes de software de la aplicación.

<p align="center"><img src="img/f20-soft-limits.jpg" alt="Travel en modo Limited con soft travel limits de 0 a 60 cm" width="700"></p>
<p align="center"><sub><b>Figura 20.</b> Travel en modo Limited con soft travel limits de 0 a 60 cm</sub></p>

| Eje | *Mode* | *Soft Travel Limits* |
| --- | --- | --- |
| Banda (rotacional) | *Unlimited*: la banda gira indefinidamente | No aplica |
| X | *Limited* | Mínimo y máximo de la carrera útil de X, con margen |
| Y | *Limited*, *Range* = 60 cm | Mínimo y máximo dentro de 0 a 60 cm, con margen |

Pulsa **Apply** y, si vuelve a aparecer la pregunta de atributos dependientes, **Sí**.

> [!NOTE]
> **Corrección a la guía de 2015.** El texto original asignaba el límite de 60 cm a un "eje_z" y dejaba "eje_y" sin límite, lo que contradice las guías siguientes (el eje Y es el que recorre 55 cm). Además, en la guía 6 se movía el límite mínimo a −1 cm para absorber un "pequeño desfase negativo" al volver a 0. Ese desfase es error de seguimiento o sobreimpulso: se diagnostica con la tendencia de posición comandada contra la real y se resuelve con sintonía y márgenes de diseño. Deja entre la posición más lejana que vas a programar y el límite un margen mayor que el error de seguimiento que midas en la [guía 5](../guia-5-instrucciones-de-movimiento/README.md).

**Descarga el proyecto** al PAC (guía 2, paso 6) antes de las pruebas siguientes.

### 3. Pruebas de conexión (*Hookup Tests*)

Es el primer contacto con cada motor: se verifica la conectividad y el sentido de giro. Se hacen **eje por eje**, con el motor sin carga y lejos de las manos.

1. Selecciona la categoría **Hookup Tests**:

   <p align="center"><img src="img/f21-hook-up-test.jpg" alt="Categoría Hookup Tests" width="700"></p>
   <p align="center"><sub><b>Figura 21.</b> Categoría Hookup Tests</sub></p>

**Prueba Marker:** verifica que llega el pulso de referencia del encoder (una vez por vuelta).

2. Abre la pestaña **Marker**:

   <p align="center"><img src="img/f22-marker.jpg" alt="Pestaña Marker" width="700"></p>
   <p align="center"><sub><b>Figura 22.</b> Pestaña Marker</sub></p>

3. Pulsa **Start** y gira a mano el eje del motor hasta que el drive detecte el pulso:

   <p align="center"><img src="img/f23-prueba-marker.png" alt="Prueba Marker en ejecución" width="460"></p>
   <p align="center"><sub><b>Figura 23.</b> Prueba Marker en ejecución</sub></p>

4. Si todo está bien, aparece *Test complete*:

   <p align="center"><img src="img/f24-prueba-marker-completada.png" alt="Prueba Marker completada" width="460"></p>
   <p align="center"><sub><b>Figura 24.</b> Prueba Marker completada</sub></p>

**Prueba Motor Feedback:** verifica que el encoder cuenta y en qué sentido.

5. Abre la pestaña **Motor Feedback**:

   <p align="center"><img src="img/f25-motor-feedback.jpg" alt="Pestaña Motor Feedback" width="700"></p>
   <p align="center"><sub><b>Figura 25.</b> Pestaña Motor Feedback</sub></p>

6. En *Test Distance* escribe una distancia pequeña (1 cm es suficiente), pulsa **Start** y gira a mano el eje del motor esa distancia:

   <p align="center"><img src="img/f26-prueba-motor-feedback.png" alt="Prueba Motor Feedback en ejecución" width="460"></p>
   <p align="center"><sub><b>Figura 26.</b> Prueba Motor Feedback en ejecución</sub></p>

7. Al recorrer la distancia, la prueba termina:

   <p align="center"><img src="img/f27-prueba-motor-feedback-completada.png" alt="Prueba Motor Feedback completada" width="460"></p>
   <p align="center"><sub><b>Figura 27.</b> Prueba Motor Feedback completada</sub></p>

**Prueba Motor and Feedback:** el drive mueve el motor y verifica que el encoder lo ve.

8. Abre la pestaña **Motor and Feedback**, escribe la distancia y pulsa **Start**:

   <p align="center"><img src="img/f28-motor-and-feedback.jpg" alt="Pestaña Motor and Feedback" width="700"></p>
   <p align="center"><sub><b>Figura 28.</b> Pestaña Motor and Feedback</sub></p>

9. El motor se mueve la distancia indicada. **Observa el sentido de giro.**

   <p align="center"><img src="img/f29-prueba-motor-and-feedback.png" alt="Prueba Motor and Feedback en ejecución" width="460"></p>
   <p align="center"><sub><b>Figura 29.</b> Prueba Motor and Feedback en ejecución</sub></p>

10. Al terminar aparece el mensaje de prueba completada:

    <p align="center"><img src="img/f30-prueba-motor-and-feedback.png" alt="Prueba Motor and Feedback completada" width="460"></p>
    <p align="center"><sub><b>Figura 30.</b> Prueba Motor and Feedback completada</sub></p>

11. Studio 5000 pregunta: ***Did the axis move in the forward direction?***

    <p align="center"><img src="img/f31-sentido-de-giro.png" alt="Pregunta sobre el sentido de giro" width="460"></p>
    <p align="center"><sub><b>Figura 31.</b> Pregunta sobre el sentido de giro</sub></p>

### 4. Polaridad: el sentido positivo debe ser el mismo en el motor, la máquina y el gemelo

Antes de responder, decide **qué sentido de giro del motor es el sentido positivo del eje en la máquina** (en el proyecto final, en el gemelo: por ejemplo, Y positivo = el cabezal se aleja del borde de la banda). El motor giró siempre hacia el mismo lado; lo que cambia es cómo lo interpreta el controlador:

- **Sí** → el resultado de la prueba queda ***Normal***:

  <p align="center"><img src="img/f32-sentido-de-giro-normal.jpg" alt="Resultado de la prueba con polaridad Normal" width="700"></p>
  <p align="center"><sub><b>Figura 32.</b> Resultado de la prueba con polaridad Normal</sub></p>

- **No** → el resultado queda ***Inverted***: el controlador invierte el sentido para que "positivo" sea el que definiste.

  <p align="center"><img src="img/f33-sentido-de-giro-invertido.jpg" alt="Resultado de la prueba con polaridad Inverted" width="700"></p>
  <p align="center"><sub><b>Figura 33.</b> Resultado de la prueba con polaridad Inverted</sub></p>

Acepta el resultado con **Accept Test Results**. Queda registrado en la categoría **Polarity**:

<p align="center"><img src="img/f34-polaridad.jpg" alt="Categoría Polarity" width="700"></p>
<p align="center"><sub><b>Figura 34.</b> Categoría Polarity</sub></p>

> [!WARNING]
> **Corrección a la guía de 2015.** La guía original decía que *Normal* gira en sentido horario y que la polaridad "no se debe modificar". La polaridad **es justamente** el ajuste que hace coincidir el sentido positivo del motor con el de la máquina. Si no coincide con el gemelo, el gemelo se moverá al revés que el servo real.

### 5. Sintonía automática (*Autotune*)

Se muestra en un eje; sintoniza los tres.

1. Selecciona la categoría **Autotune**:

   <p align="center"><img src="img/f35-sintonizacion.jpg" alt="Categoría Autotune" width="700"></p>
   <p align="center"><sub><b>Figura 35.</b> Categoría Autotune</sub></p>

2. Configura la prueba. En el laboratorio los motores no tienen carga: **Uncoupled Motor**. Valores sugeridos: *Travel Limit* 5 cm, *Speed* 10 cm/s, *Torque* 100 %.

   <p align="center"><img src="img/f36-limite-velocidad-y-movimiento.jpg" alt="Límite de recorrido, velocidad y torque de la prueba" width="700"></p>
   <p align="center"><sub><b>Figura 36.</b> Límite de recorrido, velocidad y torque de la prueba</sub></p>

3. *Direction*: **Forward Bi-directional** (primero en sentido positivo y luego en negativo).

   <p align="center"><img src="img/f37-direccion-de-autotuning.jpg" alt="Dirección de la prueba de autotune" width="700"></p>
   <p align="center"><sub><b>Figura 37.</b> Dirección de la prueba de autotune</sub></p>

4. Anota las ganancias actuales y pulsa **Start**. A los pocos segundos aparece *Test complete*:

   <p align="center"><img src="img/f38-sintonizacion-completa.png" alt="Autotune completado" width="420"></p>
   <p align="center"><sub><b>Figura 38.</b> Autotune completado</sub></p>

5. Compara las columnas *Current* y *Tuned*. Un asterisco a la izquierda marca los parámetros que cambian; cambian más cuando modificas el tipo de aplicación, la respuesta del lazo o la carga, porque esas opciones definen cómo se calculan las ganancias y los anchos de banda.

   <p align="center"><img src="img/f39-resultados-sintonizacion.jpg" alt="Resultados del autotune: valores Current y Tuned" width="700"></p>
   <p align="center"><sub><b>Figura 39.</b> Resultados del autotune: valores Current y Tuned</sub></p>

6. **Accept Tuned Values** y **OK**.

#### Qué controla cada opción

Las ganancias que el *autotune* puede ajustar (*Customize Gains to Tune*) dependen de la aplicación escogida; las casillas activas son las que cambian. Con *Application Type* = *Custom* puedes escogerlas tú:

<p align="center"><img src="img/f40-custom-medium-rigid.jpg" alt="Custom, Medium, Rigid" width="700"></p>
<p align="center"><sub><b>Figura 40.</b> Custom, Medium, Rigid</sub></p>

Con ***Tracking***, *Medium*, *Rigid* se activan el integrador de velocidad, el feedforward de velocidad, el feedforward de aceleración y el filtro pasa-bajos de torque:

<p align="center"><img src="img/f41-tracking-medium-rigid.jpg" alt="Tracking, Medium, Rigid" width="700"></p>
<p align="center"><sub><b>Figura 41.</b> Tracking, Medium, Rigid</sub></p>

Con ***Point-to-Point***, *Medium*, *Rigid*:

<p align="center"><img src="img/f42-point-to-point-medium-rigid.jpg" alt="Point-to-Point, Medium, Rigid" width="700"></p>
<p align="center"><sub><b>Figura 42.</b> Point-to-Point, Medium, Rigid</sub></p>

| Opción | Valores | Efecto |
| --- | --- | --- |
| *Application Type* | *Custom*, *Basic*, *Tracking*, *Point-to-Point*, *Constant Speed* | Qué ganancias calcula el *autotune* |
| *Loop Response* | *Low*, *Medium*, *High* | Qué tan agresivos son los lazos: más rápido pero menos margen de estabilidad |
| *Load Coupling* | *Rigid*, *Compliant* | Acople rígido o con elasticidad (correas, acoples flexibles) |

<p align="center"><img src="img/f43-tipo-de-aplicacion.jpg" alt="Opciones de Application Type" width="700"></p>
<p align="center"><sub><b>Figura 43.</b> Opciones de Application Type</sub></p>

<p align="center"><img src="img/f44-respuesta-de-lazo.jpg" alt="Opciones de Loop Response" width="700"></p>
<p align="center"><sub><b>Figura 44.</b> Opciones de Loop Response</sub></p>

<p align="center"><img src="img/f45-acoplamiento-de-carga.jpg" alt="Opciones de Load Coupling" width="700"></p>
<p align="center"><sub><b>Figura 45.</b> Opciones de Load Coupling</sub></p>

> [!TIP]
> Para la etiquetadora, prueba *Tracking* en el eje X: debe seguir a la banda con poco error. Compara en la [guía 5](../guia-5-instrucciones-de-movimiento/README.md) el error de seguimiento con *Basic* y con *Tracking*.

## Resultados esperados

Puedes escalar cada eje según su carga, definir sus límites, verificar el motor con las pruebas de conexión, fijar su polaridad y sintonizar su lazo de control. Todo, para cada uno de los tres ejes.

## Verificación

| Eje | Avance por rev. [cm] | Límites [cm] | Hookup | Polaridad | Aplicación / respuesta | Ganancias antes → después |
| --- | --- | --- | --- | --- | --- | --- |
| Banda | | — | | | | |
| X | | | | | | |
| Y | | | | | | |

- [ ] Los tres ejes trabajan en cm, con un escalado justificado por la mecánica.
- [ ] X e Y tienen *soft travel limits* con margen; la banda es *Unlimited*.
- [ ] Las tres pruebas de conexión pasaron en cada eje.
- [ ] El sentido positivo de cada eje coincide con el de la máquina (y del gemelo).
- [ ] Los tres ejes están sintonizados y anotaste las ganancias.

## Preguntas

1. Un tornillo de paso 5 mm con un reductor 3:1: ¿cuántos cm avanza la carga por revolución del motor? ¿Qué inercia ve el motor si la carga tiene $J$?
2. ¿Por qué la prueba *Marker* necesita que gires el eje al menos una vuelta?
3. Con $K_p = 30\ \text{s}^{-1}$ y sin feedforward, ¿cuánto error de seguimiento esperas a 20 cm/s? ¿Qué pasa con ese error si el eje X debe seguir a la banda?
4. ¿Por qué un acople *Compliant* lleva a ganancias más conservadoras?

## Referencias

- Rockwell Automation. *Integrated Motion on the EtherNet/IP Network: Configuration and Startup* (MOTION-UM003), 2014.
- Rockwell Automation. *Kinetix On Tour: Introducción a Kinetix Integrated Motion*, 2005.
- Rockwell Automation. *CompactLogix 5370 Controllers Specifications*, 2013.
- Ellis, G. *Control System Design Guide*, 4.ª ed. Elsevier, 2012 (capítulos de control de movimiento y feedforward).
