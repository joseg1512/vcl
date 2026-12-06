# Soporte de ESXi anidado en VCL

**Estado:** implementado y disponible en la rama de desarrollo de VCL.
**Ámbito:** captura de imágenes y aprovisionamiento de hosts ESXi anidados.

## 1. Contexto

VCL (Virtual Computing Lab) permite reservar computadoras y cargarles una imagen de sistema operativo para trabajar en ellas. En VCL, una computadora es una máquina registrada (física o virtual), una imagen es el disco de un sistema operativo capturado, y una reserva es la solicitud de un usuario que VCL satisface aprovisionando la imagen en una computadora. El nodo de gestión (management node) es el servidor que orquesta ese proceso: se conecta por SSH a la computadora, la configura y ejecuta el firewall.

ESXi es el hipervisor de VMware. Se habla de ESXi anidado cuando un host ESXi corre como invitado dentro de otro hipervisor: el ESXi que ve el usuario es una máquina virtual del host físico. El objetivo del proyecto es que un estudiante reciba un ESXi reservado y pueda crear sus propias máquinas virtuales dentro de él.

Antes de este trabajo, VCL podía aprovisionar Linux y Windows, pero no un ESXi anidado. La causa no era el aprovisionamiento de VMware, sino la preparación del invitado: el módulo de Linux ejecuta comandos de userland GNU/Linux que no existen en ESXi, que es BusyBox más sus propias herramientas (`esxcli`, `esxcfg-*`, `vim-cmd`).

## 2. Resumen

VCL ahora puede capturar la imagen de un host ESXi anidado y reservarlo como servidor. La solución tiene cuatro piezas: un módulo de sistema operativo específico para ESXi, ajustes al aprovisionamiento VMware para invitados anidados, un flujo de dos NICs (gestión y usuario) y un mecanismo de identidad de red que permite clonar la misma imagen en varias instancias sin que choquen las MAC.

## 3. Alcance

Incluido:

- Módulo de sistema operativo para ESXi (captura, usuarios, red, servicios y apagado).
- Aprovisionamiento de invitados anidados (virtualización anidada, controlador de disco y formato de disco).
- Flujo de dos NICs: gestión (privada) y usuario (pública).
- Identidad de red de los clones y soporte multi-instancia.
- Entradas de base de datos (módulo, sistemas operativos y método de conexión).

No incluido:

- Despliegue sobre el ESXi físico (Dell), pendiente de autorización.
- Firewall específico de ESXi; el análisis concluyó que no requiere cambios.

## 4. Módulos modificados o creados

| Archivo | Función |
|---|---|
| `managementnode/lib/VCL/Module/OS/Linux/ESXi.pm` | Módulo de sistema operativo para ESXi anidado. Nuevo. |
| `managementnode/lib/VCL/Module/Provisioning/VMware/VMware.pm` | Aprovisionamiento de invitados anidados y ajustes de captura. |
| `managementnode/lib/VCL/Module/Provisioning/VMware/VIM_SSH.pm` | Operaciones SSH contra el host ESXi. |
| `managementnode/lib/VCL/Module/Provisioning/VMware/vSphere_SDK.pm` | Operaciones de reconfiguración mediante el SDK de vSphere. |
| `managementnode/etc/vcl/esxi-image/vcl-vmk0-identity.sh` | Hook de identidad de red. Nuevo. |
| `managementnode/etc/vcl/esxi-image/README.md` | Guía de instalación y validación del hook. Nuevo. |
| `mysql/vcl.sql`, `mysql/update-vcl.sql` | Módulo, sistemas operativos, método de conexión y RAM mínima. |
| `managementnode/etc/vcl/vcld.conf` | Claves del almacenamiento NFS opcional del laboratorio anidado. |

## 5. Detalle

### 5.1 Módulo de sistema operativo

El módulo `ESXi.pm` hereda de `Linux.pm` solo para reutilizar los ayudantes de SSH y de archivos. No usa los métodos de Linux para captura, red, usuarios, firewall, servicios ni nombre de host, porque esos métodos emiten comandos que ESXi no tiene.

En su lugar reimplementa todo con las herramientas nativas de ESXi: gestión de cuentas y contraseñas, configuración de red (DHCP, IP estática y puerta de enlace), nombre de host, sincronización de hora, habilitación de reglas de firewall y apagado o reinicio. Durante la captura deja la imagen limpia: sin cuentas de usuario, con la contraseña de root reseteada y con el servicio SSH habilitado. Al cargar la reserva verifica las interfaces de red, ajusta la hora y fija el nombre público de la computadora.

Un detalle importante es el apagado: ESXi rechaza apagarse si no está en modo mantenimiento, así que el módulo entra en ese modo antes de apagar o reiniciar. Sin eso, el apagado forzado perdía el estado del servicio de administración del host.

### 5.2 Aprovisionamiento del invitado anidado

El aprovisionamiento de VMware crea y arranca la máquina virtual que contiene al ESXi. Para los invitados anidados se ajustó lo siguiente:

- Se agregan los parámetros de virtualización anidada cuando el host físico la soporta, salvo que la configuración del laboratorio los desactive.
- Se usa el controlador de disco PVSCSI, que es el que el invitado ESXi espera.
- En la captura de la imagen no se fuerza el formato de disco comprimido cuando el repositorio de imágenes está en el datastore del host ESXi; forzarlo ahí producía imágenes que no arrancaban.
- El filtro que separa los discos de datos del disco del sistema operativo contempla también el archivo temporal que VMware crea durante una instantánea, que antes hacía abortar la captura.

### 5.3 Flujo de dos NICs

Un nodo ESXi necesita dos redes: una de gestión, por la que el nodo de gestión lo administra, y una pública, por la que el usuario se conecta. El flujo convencional de VCL es que la NIC privada reciba su dirección por DHCP del nodo de gestión y la pública tenga una dirección estática fijada durante la carga.

El módulo ESXi había quedado con una sola interfaz, que colapsaba ambas redes. Se eliminaron esos ajustes y se volvió a la lógica base de VCL. Además, el nodo expone un portgroup para que el estudiante cree sus propias máquinas virtuales desde el Host Client de ESXi.

### 5.4 Identidad de red y multi-instancia

Cuando VCL clona la imagen de un ESXi anidado, el clon conserva las MAC de sus interfaces internas (vmk0, de gestión, y vmk1, pública) tal como estaban en la imagen capturada; no las vuelve a tomar de las NIC físicas del clon. Como el DHCP entrega la dirección privada según la MAC, todos los clones piden la misma dirección y solo el primero queda accesible. Eso impedía tener dos instancias de la misma imagen a la vez.

La solución es un script que el ESXi ejecuta en cada arranque. Empareja cada interfaz interna con su NIC física y, si la MAC no coincide con la del clon, recrea la interfaz con la MAC correcta y vuelve a pedir DHCP. Es idempotente: si coinciden, no hace nada. Además, si no puede determinar el portgroup, no toca la interfaz, para no dejar un nodo sin acceso de gestión.

El script se instala en la imagen y se empaqueta como un módulo de arranque. Esto es necesario porque en ESXi 8 el contenido de `/etc` se reconstruye en cada arranque: un archivo nuevo ahí desaparece tras un reinicio, mientras que el módulo de arranque se carga siempre.

### 5.5 Base de datos

Se agregó el módulo `os_esxi`, que apunta al nuevo módulo Perl, y dos sistemas operativos que lo usan: uno para instalación por kickstart y otro para imágenes de VMware. También se agregó el método de conexión `vSphere`, que presenta al usuario el Host Client y el acceso por vSphere, y se fijó una RAM mínima de 4096 MB para los sistemas operativos de ESXi.

## 6. Verificación

El ciclo completo se verificó en el laboratorio: captura de la imagen de un ESXi anidado, reserva y conexión al host. La multi-instancia se verificó levantando dos nodos desde la misma imagen, cada uno con su propia dirección.

## 7. Pendientes

- Desplegar sobre el ESXi físico (Dell) cuando el profesor lo autorice.
- Generalizar la identidad de red en la etapa de captura; hoy el mecanismo resuelve los clones, pero queda un ajuste pendiente para el caso de la captura.
- La instalación del hook está documentada en `managementnode/etc/vcl/esxi-image/README.md`.
