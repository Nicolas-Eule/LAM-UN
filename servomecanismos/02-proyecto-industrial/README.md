# 02 · Proyecto industrial: formadora de cajas con gemelo digital

[← Servomecanismos](../README.md) · Anterior: [Proyecto académico](../01-proyecto-academico/README.md) · Siguiente: [Proyecto final →](../03-proyecto-final/README.md)

<p align="center">
  <img src="img/case-erector-isometrico.jpg" alt="Gemelo digital en NX de la formadora de cajas Case Erector: guía lineal sobre pórtico, brazo de formado, banda transportadora y tablero" width="70%">
</p>
<p align="center"><sub>Gemelo digital de la formadora de cajas (<i>case erector</i>) en Siemens NX MCD.</sub></p>

## El problema

Una planta de manufactura en Colombia despacha sus productos en cajas de cartón reciclado que llegan plegadas y apiladas. Hoy un operario las arma a mano: es lento, repetitivo y afecta su salud. La planta compra una **formadora de cajas de tres ejes coordinados (X, Y, Z) con banda transportadora** y les pide a ustedes, el equipo de ingeniería mecatrónica, que la programen para producir al **mayor ritmo posible sin perder la coordinación entre ejes**.

El ritmo de producción (RP) lo escoge y justifica cada equipo. El enunciado 2026-2S indica que lo habitual es 5 < RP < 10 y que **se espera 10 ≤ RP ≤ 20 cajas/minuto**.

## Arquitectura: todo corre en la máquina virtual

```mermaid
flowchart LR
    S5K["Studio 5000<br/>Logix Designer v32"] -- descarga --> EMU["Logix Emulate<br/>controlador 5570<br/>ejes virtuales"]
    EMU <-- "Virtual Backplane" --> LINX["RSLinx Classic<br/>servidor OPC DA"]
    LINX <-- "OPC DA<br/>posiciones de los ejes" --> NX["NX MCD<br/>gemelo de la formadora"]
```

El controlador es la única autoridad sobre los ejes. El gemelo lee sus posiciones y muestra el movimiento; nunca comanda un eje directamente.

## Lo que recibes y lo que haces

| Recibes | Haces |
| --- | --- |
| Gemelo digital en NX MCD con cuerpos, juntas, sensores y señales definidos | Conectarlo por OPC DA al controlador emulado |
| Programa Ladder base con configuración, ejes y las rutinas `Main`, Process Setup, Process Reset y `NX_Signals` | Entender su Grafcet y completar **`B_Process_Formado`** y **`C_Process_Home`** |
| Geometría de la máquina (recorridos de los ejes) | Calcular los perfiles trapezoidales de cada eje en cada etapa |
| Tendencias (Trends) preconfiguradas en Studio 5000 | Validar el ciclo completo y medir el ritmo real |

## Objetivos

Al terminar podrás:

1. Calcular y justificar perfiles de movimiento trapezoidales a partir de un ritmo de producción.
2. Leer un programa Ladder estructurado como Grafcet y completar sus etapas con instrucciones MAM y MAS.
3. Enlazar el controlador con el gemelo digital por OPC DA y operar el sistema ciberfísico completo.
4. Validar el movimiento con tendencias y proponer mejoras a la secuencia.

## Antes de empezar

- [ ] Instalaste el software con la [guía de instalación](../guias-pac-y-servomecanismos/00-instalacion-software/README.md) y pasa la prueba de humo.
- [ ] Repasaste la [guía 0](../guias-pac-y-servomecanismos/guia-0-arquitectura-y-laboratorio/README.md) (arquitectura PAC, drive, motor), la [guía 4](../guias-pac-y-servomecanismos/guia-4-lenguajes-tags-y-estados-del-eje/README.md) (Ladder y estados del eje) y la [guía 5](../guias-pac-y-servomecanismos/guia-5-instrucciones-de-movimiento/README.md) (MAM, MAS, MAJ, MAH).
- [ ] Tienes a mano el manual *Logix 5000 Controllers Motion Instructions* (MOTION-RM002), capítulo 3.
- [ ] El equipo acordó roles: cálculo de perfiles, programación, integración con el gemelo y documentación.

## Guías del proyecto

| # | Guía | Pregunta que responde |
| --- | --- | --- |
| 1 | [La máquina y su ciclo](01-la-maquina-y-el-ciclo.md) | ¿Qué hace cada eje en cada etapa? |
| 2 | [Perfiles trapezoidales](02-perfiles-trapezoidales.md) | ¿Qué velocidad y aceleración necesita cada movimiento? |
| 3 | [Programa base y Grafcet](03-programa-base-y-grafcet.md) | ¿Cómo está organizado el programa que recibo? |
| 4 | [Completar Formado y Home](04-completar-formado-y-home.md) | ¿Qué rungs y parámetros debo programar? |
| 5 | [Corrida con el gemelo](05-corrida-con-el-gemelo.md) | ¿Cómo pongo a funcionar el sistema ciberfísico? |
| 6 | [Validación y optimización](06-validacion-y-optimizacion.md) | ¿Cumple el ritmo? ¿Cómo lo mejoro? |

Herramienta: [`herramientas/perfil_trapezoidal.py`](herramientas/perfil_trapezoidal.py), para **verificar** los cálculos hechos a mano.

## Cronograma

| Semana | Fecha | Sesión |
| --- | --- | --- |
| 12 | Jue 12 nov | Control industrial 1/4: arquitectura PLC/PAC, servodrive, motor, encoder; especificación secuencial con Grafcet |
| 12 | Vie 13 nov | Control industrial 2/4: de Grafcet a Ladder para la formadora de cajas |
| 13 | Jue 19 nov | Control industrial 3/4: laboratorio Studio 5000; ejes e instrucciones de movimiento en Ladder |
| 13 | Vie 20 nov | Control industrial 4/4: integración controlador–gemelo digital; puesta en marcha virtual |
| Cierre | Mar 15 dic | Entrega del documento del proyecto industrial |

> [!TIP]
> Instala la máquina virtual **antes** de la semana 12. Son 37 archivos comprimidos y la descompresión toma tiempo; los problemas de instalación se resuelven mejor con anticipación.

## Archivos que necesitas

Los archivos pesados se distribuyen por Google Classroom y no están en este repositorio.
Puedes consultar el siguiente Drive para su descarga (https://drive.google.com/drive/folders/1z1yvjkO-WisY2mIZHOyFzvlU-J-FBsGl?usp=drive_link)

| Archivo | Dónde | Para qué |
| --- | --- | --- |
| `VM_DIGITAL-TWIN_WIN10X64.zip.001` … `.037` | Classroom (dos carpetas compartidas: partes 1–20 y 21–37) | Máquina virtual con todo el software |
| `VMware-player-full-16.2.5-20904516.exe` | Classroom | Ejecutar la máquina virtual |
| `BOX_FORMING_LADDER_RS32_logixEmulate.ACD` | Classroom, carpeta *Proyecto Industrial* | Programa Ladder base de la formadora |
| `000 - CASE ERECTOR CYBER PHYSICAL SYSTEM` | Dentro de la VM: `Documentos\BOX_FORMING_CPS_CONTROL_EMULATED\BOX_FORMING_DIGITAL_TWIN-NX-12_V0.5` | Gemelo digital de la formadora |
| *Logix 5000 Controllers Motion Instructions* (MOTION-RM002) | Classroom o [Rockwell Literature Library](https://literature.rockwellautomation.com) | Referencia de MAM, MAS, MAJ, MAH, MAG |

## Entregables

[Entregables y evaluación del proyecto industrial](entregables-y-evaluacion.md): informe técnico (máximo 20 páginas), reporte de proceso (máximo 6 páginas) y sustentación.
