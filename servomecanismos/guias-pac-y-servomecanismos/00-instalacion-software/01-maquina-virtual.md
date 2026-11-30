# 01 · Máquina virtual

[← Instalación](README.md) · Siguiente: [Studio 5000, Logix Emulate y RSLinx →](02-studio5000-emulate-rslinx.md)

**Resultado:** VMware Workstation Player instalado, la máquina virtual corriendo y el programa base de la formadora copiado en su carpeta de trabajo.

Una máquina virtual es un computador completo (aquí, un Windows 10 con todo el software del curso) que corre como un programa dentro de tu computador. Así todos trabajan con las mismas versiones, sin instalar licencias industriales en cada equipo.

## 1. Descargar los archivos

Por el límite de almacenamiento de Google, la máquina virtual está dividida en **37 archivos** repartidos en dos carpetas compartidas en Classroom:

- Carpeta 1: `VM_DIGITAL-TWIN_WIN10X64.zip.001` a `.020`
- Carpeta 2: `VM_DIGITAL-TWIN_WIN10X64.zip.021` a `.037`

Descarga los 37 archivos en **una misma carpeta** de un disco con al menos 100 GB libres.

> [!TIP]
> Antes de descomprimir, verifica que estén los 37 archivos y que ninguno haya quedado como descarga parcial (`.crdownload` o tamaño 0). Un archivo incompleto hace fallar la descompresión al final del proceso.

## 2. Descomprimir con WinRAR

1. Ubica el primer archivo, `VM_DIGITAL-TWIN_WIN10X64.zip.001`. Con WinRAR instalado, Windows lo reconoce como archivo WinRAR:

   <p align="center"><img src="img/f04-partes-zip-de-la-maquina-virtual.jpg" alt="Partes de la máquina virtual; la primera se reconoce como archivo WinRAR" width="700"></p>
   <p align="center"><sub><b>Figura 4.</b> Partes de la máquina virtual; la primera se reconoce como archivo WinRAR</sub></p>

2. Clic derecho sobre el `.001` → **Extraer en "VM_DIGITAL-TWIN_WIN10X64\\"**:

   <p align="center"><img src="img/f05-extraer-con-winrar.jpg" alt="Extraer con WinRAR desde el menú contextual" width="520"></p>
   <p align="center"><sub><b>Figura 5.</b> Extraer con WinRAR desde el menú contextual</sub></p>

3. Al terminar el `.001`, WinRAR toma automáticamente el `.002` y sigue hasta el `.037`. No abras ni muevas los archivos mientras tanto.

## 3. Instalar VMware Workstation Player

Usa **VMware Workstation Player 16.2.5** (`VMware-player-full-16.2.5-20904516.exe`, disponible en Classroom). Es la versión probada en semestres anteriores y ejecuta la máquina virtual sin inconvenientes en distintos computadores.

> [!NOTE]
> VMware ahora es de Broadcom. Para descargarlo del fabricante hay que crear una cuenta (con el correo institucional) en [profile.broadcom.com](https://profile.broadcom.com/web/registration) y descargar desde la [página de Workstation](https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion); el proceso no es intuitivo (guía de Broadcom: [artículo 397417](https://knowledge.broadcom.com/external/article/397417)). Las versiones más recientes (Workstation Pro 17 y 25H2) **no se han probado** con esta máquina virtual; si decides usarlas, cuéntale al monitor cómo te fue.

<p align="center"><img src="img/f06-descarga-vmware-player.jpg" alt="Página de descarga de VMware Workstation Player (versión 16)" width="560"></p>
<p align="center"><sub><b>Figura 6.</b> Página de descarga de VMware Workstation Player (versión 16)</sub></p>

1. Ejecuta el instalador y avanza con **Next**:

   <p align="center"><img src="img/f07-asistente-de-instalacion-vmware.jpg" alt="Asistente de instalación de VMware Workstation 16 Player" width="520"></p>
   <p align="center"><sub><b>Figura 7.</b> Asistente de instalación de VMware Workstation 16 Player</sub></p>

2. Acepta los términos de licencia. En *Custom Setup* marca las dos casillas: **Enhanced Keyboard Driver** (para usar el teclado del computador dentro de la VM) y **Add VMware Workstation console tools into system PATH**:

   <p align="center"><img src="img/f08-custom-setup-vmware.png" alt="Custom Setup con las dos casillas marcadas" width="560"></p>
   <p align="center"><sub><b>Figura 8.</b> Custom Setup con las dos casillas marcadas</sub></p>

3. En *User Experience Settings* puedes dejar los valores por defecto y continuar con **Next**:

   <p align="center"><img src="img/f10-user-experience-settings.jpg" alt="User Experience Settings" width="440"></p>
   <p align="center"><sub><b>Figura 10.</b> User Experience Settings</sub></p>

4. Deja que termine la instalación:

   <p align="center"><img src="img/f09-instalando-vmware.png" alt="Instalación en curso" width="440"></p>
   <p align="center"><sub><b>Figura 9.</b> Instalación en curso</sub></p>

5. Al abrir VMware Player por primera vez, escoge **uso gratuito no comercial** (*Use VMware Workstation 16 Player for free for non-commercial use*):

   <p align="center"><img src="img/f11-licencia-uso-no-comercial.png" alt="Licencia de uso gratuito no comercial" width="420"></p>
   <p align="center"><sub><b>Figura 11.</b> Licencia de uso gratuito no comercial</sub></p>

6. El programa revisa si hay versiones nuevas. Si ofrece actualizar a la 17, **no actualices**: la máquina virtual se probó con la 16.

   <p align="center"><img src="img/f12-aviso-de-actualizacion.jpg" alt="Aviso de versión nueva disponible" width="460"></p>
   <p align="center"><sub><b>Figura 12.</b> Aviso de versión nueva disponible</sub></p>

7. Queda abierta la ventana principal de VMware Player:

   <p align="center"><img src="img/f13-inicio-vmware-player.jpg" alt="Ventana principal de VMware Workstation 16 Player" width="560"></p>
   <p align="center"><sub><b>Figura 13.</b> Ventana principal de VMware Workstation 16 Player</sub></p>

## 4. Abrir y configurar la máquina virtual

1. **Open a Virtual Machine** → entra a la carpeta descomprimida → selecciona `VM_DIGITAL-TWIN_WIN10X64.vmx` → **Abrir**:

   <p align="center"><img src="img/f14-abrir-archivo-vmx.png" alt="Abrir el archivo .vmx de la máquina virtual" width="560"></p>
   <p align="center"><sub><b>Figura 14.</b> Abrir el archivo .vmx de la máquina virtual</sub></p>

2. Aparece la máquina `VM_DIGITAL-TWIN_V32` con dos opciones abajo a la derecha: **Play virtual machine** y **Edit virtual machine settings**.

   <p align="center"><img src="img/f15-maquina-virtual-cargada.jpg" alt="Máquina virtual cargada en VMware Player" width="600"></p>
   <p align="center"><sub><b>Figura 15.</b> Máquina virtual cargada en VMware Player</sub></p>

3. Antes de encenderla, entra a **Edit virtual machine settings** y ajusta los recursos según tu computador:

   | Parámetro | Valor sugerido |
   | --- | --- |
   | Memoria | La RAM física menos unos 2 GB (por ejemplo, 6 GB en un equipo de 8 GB; 12–14 GB en uno de 16 GB) |
   | Procesadores | La mitad de los núcleos físicos (mínimo 2) |
   | Adaptador de red | Déjalo como viene para el proyecto industrial |

4. **Play virtual machine**. En algunos computadores aparece un mensaje informativo sobre *side channel mitigations*: continúa con **OK**.

   <p align="center"><img src="img/f16-aviso-side-channel-mitigations.png" alt="Mensaje informativo sobre side channel mitigations" width="520"></p>
   <p align="center"><sub><b>Figura 16.</b> Mensaje informativo sobre side channel mitigations</sub></p>

5. En la mayoría de computadores aparece la pregunta de si la máquina fue movida o copiada: responde **I Copied It**.

   <p align="center"><img src="img/f17-moved-or-copied.png" alt="Pregunta 'moved or copied': responder I Copied It" width="500"></p>
   <p align="center"><sub><b>Figura 17.</b> Pregunta "moved or copied": responder I Copied It</sub></p>

6. El arranque puede tardar varios minutos: primero una pantalla negra con el logo de Windows y luego el escritorio azul de la VM. En el menú Inicio deben estar NX (Siemens), RSLinx Classic y OPC Test Client, Studio 5000 Logix Emulate y Studio 5000:

   <p align="center"><img src="img/f18-menu-inicio-de-la-vm.png" alt="Menú Inicio de la máquina virtual con el software del curso" width="480"></p>
   <p align="center"><sub><b>Figura 18.</b> Menú Inicio de la máquina virtual con el software del curso</sub></p>

## 5. Copiar el programa base

1. Descarga de Classroom (carpeta *Proyecto Industrial*) el archivo `BOX_FORMING_LADDER_RS32_logixEmulate.ACD`.
2. Dentro de la VM, en **Documentos**, abre `BOX_FORMING_CPS_CONTROL_EMULATED`. Tiene dos subcarpetas:
   - `BOX_FORMING_DIGITAL_TWIN-NX-12_V0.5`: archivos de NX del gemelo.
   - `BOX_FORMING_LADDER -RS32_LogixEmulate`: inicialmente vacía.
3. Copia el `.ACD` en `BOX_FORMING_LADDER -RS32_LogixEmulate`. La VM admite copiar y pegar (o arrastrar) archivos desde tu computador.

```text
Documentos\
└── BOX_FORMING_CPS_CONTROL_EMULATED\
    ├── BOX_FORMING_DIGITAL_TWIN-NX-12_V0.5\
    │   └── 000 - CASE ERECTOR CYBER PHYSICAL SYSTEM   ← gemelo
    └── BOX_FORMING_LADDER -RS32_LogixEmulate\
        └── BOX_FORMING_LADDER_RS32_logixEmulate.ACD   ← programa base
```

> [!TIP]
> Guarda una copia sin modificar del `.ACD` base fuera de la VM. Si algo se daña, vuelves a empezar desde ahí sin descargar de nuevo.

## Verificación

- [ ] VMware Workstation Player 16 instalado.
- [ ] La VM arranca y muestra el menú Inicio con el software del curso.
- [ ] El `.ACD` base está en su carpeta dentro de la VM.

**Siguiente:** [Studio 5000, Logix Emulate y RSLinx →](02-studio5000-emulate-rslinx.md)
