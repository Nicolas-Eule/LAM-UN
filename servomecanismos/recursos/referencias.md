# Referencias y material original

[← Servomecanismos](../README.md)

## Material del curso (Classroom)

Estos documentos son la base de las guías de este repositorio. Se distribuyen por Google Classroom.

| Documento | Autores | Usado en |
| --- | --- | --- |
| *Programa de la Asignatura Servomecanismos v2026-2S* | V. H. Grisales Palacio | [Página del curso](../README.md) |
| *Proyecto Industrial de la Asignatura v2026-2S: Programación de Control de Movimiento Industrial* | V. H. Grisales Palacio | [Proyecto industrial](../02-proyecto-industrial/entregables-y-evaluacion.md) |
| *Guía de Box Forming Motion Control Project* (actualización junio 2023) | H. Forero Correa, V. H. Grisales Palacio | Proyecto industrial e instalación |
| *Recomendaciones Proyecto Industrial Servomecanismos v25-2S* | V. H. Grisales Palacio | Instalación y proyecto industrial |
| *Guía de comunicación Logix Emulate con Studio 5000* (v32) | Laboratorio de Automatización de Máquinas | [Instalación](../guias-pac-y-servomecanismos/00-instalacion-software/README.md) |
| *Guías para Control de Movimiento de Servomecanismos usando la Plataforma Industrial CompactLogix de Allen Bradley*, guías 0 a 6 (2015) | E. H. Sepúlveda Oviedo y D. A. Sáenz Ardila (estudiantes asistentes), K. A. Pulido (ingeniero laboratorista), V. H. Grisales Palacio (profesor director) | [Guías de PAC y servomecanismos](../guias-pac-y-servomecanismos/README.md) |

### Correspondencia con las guías de 2015

| Guía 2015 | Contenido | Guía de este repositorio |
| --- | --- | --- |
| 0 · Presentación general | Arquitectura, PAC, Studio 5000, red del laboratorio | [Guía 0 · Arquitectura y laboratorio](../guias-pac-y-servomecanismos/guia-0-arquitectura-y-laboratorio/README.md) |
| 1 · Configuración hardware-software I | Proyecto, controlador, red, módulos de E/S | [Guía 1 · Proyecto y módulos de E/S](../guias-pac-y-servomecanismos/guia-1-proyecto-y-modulos-io/README.md) |
| 2 · Configuración hardware-software II | Drives, grupo de movimiento, ejes, descarga | [Guía 2 · Drives y ejes](../guias-pac-y-servomecanismos/guia-2-drives-y-ejes/README.md) |
| 3 · Configuración hardware-software III | Escalado, pruebas de conexión, polaridad, sintonía | [Guía 3 · Escalado y puesta en marcha](../guias-pac-y-servomecanismos/guia-3-escalado-y-puesta-en-marcha/README.md) |
| 4 · Programación de movimiento I | Lenguajes, tags, instrucciones de estado y parada | [Guía 4 · Lenguajes, tags y estados del eje](../guias-pac-y-servomecanismos/guia-4-lenguajes-tags-y-estados-del-eje/README.md) |
| 5 · Programación de movimiento II | UDT, MAS, MAH, MAJ, MAM, MAG | [Guía 5 · Instrucciones de movimiento](../guias-pac-y-servomecanismos/guia-5-instrucciones-de-movimiento/README.md) |
| 6 · Programación de movimiento III | Secuencia por pasos, engranaje, ventana de pegante | [Guía 6 · Secuencia de la etiquetadora](../guias-pac-y-servomecanismos/guia-6-secuencia-de-la-etiquetadora/README.md) |

### Correcciones aplicadas al material original

| Origen | Corrección | Dónde |
| --- | --- | --- |
| Guía 2023, ec. 12 | El término $(V_{max}/a)^2$ debe ser $V_{max}^2/a$ | [Perfiles trapezoidales](../02-proyecto-industrial/02-perfiles-trapezoidales.md) |
| Guía 2015-0 | La leyenda de la red del laboratorio no coincidía con las letras de la figura | [Guía 0](../guias-pac-y-servomecanismos/guia-0-arquitectura-y-laboratorio/README.md) |
| Guías 2015-0 y 4 | La lista de instrucciones (IL) fue declarada obsoleta en la IEC 61131-3 ed. 3 (2013) y retirada en la ed. 4 (2025) | [Guía 4](../guias-pac-y-servomecanismos/guia-4-lenguajes-tags-y-estados-del-eje/README.md) |
| Guía 2015-1 | Firmware 21 o 23: los PAC y Studio 5000 se actualizaron después | [Guía 1](../guias-pac-y-servomecanismos/guia-1-proyecto-y-modulos-io/README.md) |
| Guía 2015-2 | En el catálogo del motor, A es la clase de 200 V, no "230 V"; el motor no tiene freno | [Guía 2](../guias-pac-y-servomecanismos/guia-2-drives-y-ejes/README.md) |
| Guía 2015-3 | Escalado "1 cm por revolución" sin base mecánica; ahora sale de la transmisión | [Guía 3](../guias-pac-y-servomecanismos/guia-3-escalado-y-puesta-en-marcha/README.md) |
| Guía 2015-3 | Límite de 60 cm asignado a un "eje_z" inexistente | [Guía 3](../guias-pac-y-servomecanismos/guia-3-escalado-y-puesta-en-marcha/README.md) |
| Guía 2015-3 | La polaridad sí se ajusta: hace coincidir el sentido del motor con el de la máquina | [Guía 3](../guias-pac-y-servomecanismos/guia-3-escalado-y-puesta-en-marcha/README.md) |
| Guía 2015-4 | MGS, MGSD, MSO… son instrucciones de estado, no de seguridad funcional | [Guía 4](../guias-pac-y-servomecanismos/guia-4-lenguajes-tags-y-estados-del-eje/README.md) y [seguridad](../03-proyecto-final/01-seguridad-y-reglas.md) |
| Guía 2015-4 | `STAR_ALL` debe ser `START_ALL` | [Guía 4](../guias-pac-y-servomecanismos/guia-4-lenguajes-tags-y-estados-del-eje/README.md) |
| Guía 2015-5 | MAS con *Change Decel* = No usa la desaceleración máxima del eje, no para en seco | [Guía 5](../guias-pac-y-servomecanismos/guia-5-instrucciones-de-movimiento/README.md) |
| Guía 2015-5 | Habilitar el servo y arrancar un jog con el mismo pulsador | [Guías 4 y 5](../guias-pac-y-servomecanismos/guia-5-instrucciones-de-movimiento/README.md) |
| Guías 2015-5 y 6 | El jerk se ignora con perfil trapezoidal | [Guía 5](../guias-pac-y-servomecanismos/guia-5-instrucciones-de-movimiento/README.md) |
| Guía 2015-6 | `MOTION_INSTRUCTION[2]` tiene 2 elementos, no 3 | [Guía 6](../guias-pac-y-servomecanismos/guia-6-secuencia-de-la-etiquetadora/README.md) |
| Guía 2015-6 | El `.PC` del MAM del ciclo anterior hacía saltar la espera de caja desde el segundo ciclo | [Guía 6](../guias-pac-y-servomecanismos/guia-6-secuencia-de-la-etiquetadora/README.md) |
| Guía 2015-6 | Relación de engranaje 2 no sigue a la caja; con ejes en cm es 1 | [Guía 6](../guias-pac-y-servomecanismos/guia-6-secuencia-de-la-etiquetadora/README.md) |
| Guía 2015-6 | Límite blando movido a −1 cm sin diagnosticar el error de seguimiento | [Guía 6](../guias-pac-y-servomecanismos/guia-6-secuencia-de-la-etiquetadora/README.md) |

## Manuales del fabricante

- *Logix 5000 Controllers Motion Instructions*, Rockwell Automation, MOTION-RM002. Disponible en Classroom y en [Rockwell Literature Library](https://literature.rockwellautomation.com).
- Documentación en línea de las instrucciones de Studio 5000 Logix Designer: [MAM](https://www.rockwellautomation.com/en-us/docs/studio-5000-logix-designer/38-01/contents-ditamap/instruction-set/instructions/motion-axis-move--mam-.html) · [MAJ](https://www.rockwellautomation.com/en-hu/docs/studio-5000-logix-designer/37-00/contents-ditamap/instruction-set/instructions/motion-move-instructions/motion-axis-jog--maj-.html) · [MAS](https://www.rockwellautomation.com/en-fi/docs/studio-5000-logix-designer/37-00/contents-ditamap/instruction-set/instructions/motion-move-instructions/motion-axis-stop--mas-.html)
- *Integrated Motion on the EtherNet/IP Network: Configuration and Startup*, Rockwell Automation, MOTION-UM003.
- *Kinetix 350 Single-axis EtherNet/IP Servo Drives User Manual*, Rockwell Automation, 2097-UM002.
- [Ficha del controlador 1769-L30ERM](https://www.rockwellautomation.com/en-us/products/details.1769-L30ERM.html), Rockwell Automation.

## Normas

- IEC 61131-3:2025, *Programmable controllers – Part 3: Programming languages* (edición 4). Ver también [PLCopen: IEC 61131-3](https://plcopen.org/iec-61131-3) y [PLCopen Motion Control](https://plcopen.org/technical-activities/motion-control).
- IEC 60848:2013, *GRAFCET specification language for sequential function charts*.
- IEC 60204-1, *Safety of machinery – Electrical equipment of machines*.
- ISO 13849-1 e IEC 62061, seguridad funcional de máquinas; ISO 13850, función de parada de emergencia.

## Bibliografía del curso

Tomada del programa de la asignatura v2026-2S.

**Máquinas y mecanismos**

- Norton, R. L. *Diseño de maquinaria: síntesis y análisis de máquinas y mecanismos*. McGraw-Hill, 2009.
- Shigley, J. E. *Teoría de máquinas y mecanismos*. McGraw-Hill, 1991.
- Tsai, L.-W. *Robot Analysis: The Mechanics of Serial and Parallel Manipulators*. Wiley-IEEE, 1999.
- Siciliano, B.; Sciavicco, L.; Villani, L.; Oriolo, G. *Robotics: Modelling, Planning and Control*. Springer.
- Spong, M. W.; Hutchinson, S.; Vidyasagar, M. *Robot Modeling and Control*. John Wiley & Sons, 2006.

**Actuadores (motores eléctricos)**

- Kuo, B. C. *Automatic Control Systems*, 7.ª ed. Prentice Hall, 1995.
- Crowder, R. *Electric Drives and Electromechanical Systems*. Newnes-Elsevier, 2006.
- Hughes, A.; Drury, B. *Electric Motors and Drives: Fundamentals, Types and Applications*, 4.ª ed. Newnes-Elsevier, 2013.

**Electrónica de potencia**

- Rashid, M. H. *Electrónica de potencia: circuitos, dispositivos y aplicaciones*, 3.ª ed. Pearson Prentice Hall, 2004.

**Control de movimiento**

- Kirckof, G. *Servomotor Sizing and Application*. ISA, 2012.
- Reynders, D.; Rawtani, J. *Practical Motion Control for Engineers & Technicians*. IDC Technologies, 2011.
- Moritz, F. G. *Electromechanical Motion Systems: Design and Simulation*. John Wiley & Sons, 2014.
- Munnig Schmidt, R.; Schitter, G.; Rankers, A.; Van Eijk, J. *The Design of High Performance Mechatronics*, 2.ª ed. Delft University Press, 2014.
- Gurocak, H. *Industrial Motion Control: Motor Selection, Drives, Controller Tuning, Applications*. John Wiley & Sons, 2015.
- Ellis, G. *Control System Design Guide*, 4.ª ed. Elsevier, 2012 (disponible en ScienceDirect con la suscripción de la Universidad).
