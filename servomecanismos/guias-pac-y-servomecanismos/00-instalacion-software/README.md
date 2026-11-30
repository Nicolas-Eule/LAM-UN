# 00 · Instalación y uso del software

[← Guías de PAC y servomecanismos](../README.md)

Estas guías te llevan desde un computador sin nada instalado hasta el gemelo digital de la formadora de cajas moviéndose con un programa que corre en un controlador emulado. Al terminarlas sabrás:

- poner a correr la máquina virtual del curso;
- crear un controlador emulado, comunicarte con él y descargarle un programa;
- programar y probar un rung en Ladder;
- publicar los tags del controlador por OPC DA y conectarlos al gemelo en NX MCD.

Con eso tienes todo lo necesario para el [proyecto industrial](../../02-proyecto-industrial/README.md) (Parte 1, formadora de cajas). Lo que aprendes aquí, más las [guías 0 a 6](../README.md), es la base para conectar por tu cuenta el gemelo de la etiquetadora con el PAC físico en el [proyecto final](../../03-proyecto-final/README.md) (Parte 2).

## Qué hay en la máquina virtual

La máquina virtual `VM_DIGITAL-TWIN_WIN10X64` (Windows 10 de 64 bits) trae instalado:

| Software | Versión | Función |
| --- | --- | --- |
| Studio 5000 Logix Designer | v32 | Programar el controlador en Ladder y ver tendencias (Trends) |
| Studio 5000 Logix Emulate | — | Emular un controlador Logix 5570 con ejes virtuales |
| RSLinx Classic | — | Drivers de comunicación y servidor OPC DA (*RSLinx OPC Server*) |
| OPC Test Client | — | Verificar que los tags del controlador se publican por OPC |
| OPC Core Components | x86 y x64 | Librerías OPC DA para Windows 10 |
| Siemens NX Mechatronics Concept Designer | NX 12, modelo v0.5 | Gemelo digital de la formadora de cajas |

<p align="center"><img src="img/f03-escritorio-de-la-maquina-virtual.png" alt="Escritorio de la máquina virtual con el software instalado" width="520"></p>
<p align="center"><sub><b>Figura 3.</b> Escritorio de la máquina virtual con el software instalado</sub></p>

## Requisitos del computador

Sirve un computador de escritorio o portátil con:

| Recurso | Mínimo |
| --- | --- |
| Memoria RAM | 8 GB (16 GB recomendado) |
| Disco libre | 100 GB (mejor en SSD) |
| Procesador | Intel Core i5 de 6.ª generación o superior |
| Sistema operativo | Windows 10 u 11 |
| BIOS/UEFI | Virtualización habilitada (Intel VT-x / AMD-V) |

<table>
  <tr>
    <td align="center">

<p align="center"><img src="img/f01-computador-de-escritorio.png" alt="Computador de escritorio" width="220"></p>
<p align="center"><sub><b>Figura 1.</b> Computador de escritorio</sub></p>

</td>
    <td align="center">

<p align="center"><img src="img/f02-computador-portatil.png" alt="Computador portátil" width="240"></p>
<p align="center"><sub><b>Figura 2.</b> Computador portátil</sub></p>

</td>
  </tr>
</table>

> [!IMPORTANT]
> Si la máquina virtual no arranca o VMware indica que la virtualización no está disponible, revisa primero que esté habilitada en la BIOS del computador.

## Cómo encajan los programas

```mermaid
flowchart LR
    S5["Studio 5000<br/>Logix Designer<br/>(escribes el programa)"] -- "descarga" --> EM["Logix Emulate<br/>(ejecuta el programa)"]
    RS["RSLinx Classic<br/>driver Virtual Backplane<br/>+ servidor OPC DA"] --- EM
    S5 -. "se comunica a través de" .-> RS
    OPC["OPC Test Client<br/>(verificas los tags)"] -- "lee" --> RS
    NX["NX MCD<br/>gemelo digital"] -- "lee y escribe tags<br/>por OPC DA" --> RS
```

En el proyecto final cambia una sola pieza: en vez de Logix Emulate, el programa corre en el PAC físico del laboratorio, y RSLinx llega a él por Ethernet. El resto de la cadena es la misma.

## Pasos

| # | Guía | Resultado |
| --- | --- | --- |
| 1 | [Máquina virtual](01-maquina-virtual.md) | VMware instalado, la VM arranca y el archivo base `.ACD` está en su carpeta |
| 2 | [Studio 5000, Logix Emulate y RSLinx](02-studio5000-emulate-rslinx.md) | Un controlador emulado, el driver de comunicación, un primer programa probado y el programa base de la formadora en *Remote Run* |
| 3 | [OPC DA y gemelo en NX MCD](03-opc-da-y-nx-mcd.md) | Los tags se ven en OPC Test Client y el gemelo se mueve con el controlador |
| 4 | [Problemas frecuentes](04-problemas-frecuentes.md) | Consulta cuando algo no funcione |

### Prueba de humo

Antes de pasar al proyecto industrial, verifica:

- [ ] La VM arranca y muestra el escritorio de Windows.
- [ ] Hiciste la prueba de arranque y parada en un controlador emulado (guía 2, parte C).
- [ ] `BOX_FORMING_LADDER_RS32_logixEmulate.ACD` abre en Studio 5000 y está en *Remote Run* en el controlador emulado.
- [ ] OPC Test Client muestra `Eje_X_Posicion_Actual`, `Eje_Y_Posicion_Actual` y `Eje_Z_Posicion_Actual` con calidad *Good*.
- [ ] NX abre `000 - CASE ERECTOR CYBER PHYSICAL SYSTEM`, las señales están mapeadas y, con `START_ALL`, la banda se mueve y aparecen cajas.

## Fuentes

- *Recomendaciones Proyecto Industrial Servomecanismos v25-2S*, V. H. Grisales Palacio.
- *Guía de comunicación Logix Emulate con Studio 5000* (v32), Laboratorio de Automatización de Máquinas.
- *Guía de Box Forming Motion Control Project* (actualización junio de 2023), H. Forero Correa y V. H. Grisales Palacio, secciones 4, 5 y 6.4.
