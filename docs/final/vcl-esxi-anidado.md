# Soporte de ESXi anidado en VCL

**Estado:** implementado y disponible en la rama de desarrollo de VCL.
**Ámbito:** captura de imágenes y aprovisionamiento de hosts ESXi anidados.

## 1. Resumen

VCL puede capturar la imagen de un host ESXi que corre como invitado (ESXi anidado) y reservarlo como servidor para un usuario. Antes no era posible: el módulo de Linux de VCL ejecuta comandos de userland GNU/Linux que no existen en ESXi (que es BusyBox más `esxcli`, `esxcfg-*` y `vim-cmd`), así que la preparación del invitado, la red y el apagado fallaban.

La solución tiene cuatro piezas: un módulo OS específico para ESXi, ajustes al aprovisionamiento VMware para guests anidados, un flujo de dos NICs (gestión y usuario) y un hook de identidad de red que permite clonar la misma imagen en varias instancias sin que choquen las MAC.

## 2. Alcance

Incluido:

- Módulo OS ESXi (captura, usuarios, red, servicios y apagado).
- Aprovisionamiento de ESXi anidado (virtualización anidada, PVSCSI y formato de disco).
- Flujo de dos NICs: gestión (privada) y usuario (pública).
- Identidad de red de los clones y soporte multi-instancia.
- Entradas de base de datos (módulo, sistemas operativos y método de conexión).

No incluido:

- Despliegue sobre el ESXi físico (Dell), pendiente de autorización.
- Firewall específico de ESXi; el análisis concluyó que no requiere cambios.

## 3. Módulos modificados o creados

| Archivo | Función |
|---|---|
| `managementnode/lib/VCL/Module/OS/Linux/ESXi.pm` | Módulo OS para ESXi anidado. Nuevo. |
| `managementnode/lib/VCL/Module/Provisioning/VMware/VMware.pm` | Aprovisionamiento de guests anidados y ajustes de captura. |
| `managementnode/lib/VCL/Module/Provisioning/VMware/VIM_SSH.pm` | Operaciones SSH contra el host ESXi. |
| `managementnode/lib/VCL/Module/Provisioning/VMware/vSphere_SDK.pm` | Operaciones de reconfiguración vía SDK. |
| `managementnode/etc/vcl/esxi-image/vcl-vmk0-identity.sh` | Hook de identidad de red. Nuevo. |
| `managementnode/etc/vcl/esxi-image/README.md` | Guía de instalación y validación del hook. Nuevo. |
| `mysql/vcl.sql`, `mysql/update-vcl.sql` | Módulo, sistemas operativos, método de conexión y RAM mínima. |
| `managementnode/etc/vcl/vcld.conf` | Claves del almacenamiento NFS del laboratorio anidado. |

## 4. Detalle

### 4.1 Módulo OS ESXi

`ESXi.pm` hereda de `Linux.pm` solo para reutilizar los helpers de SSH y archivos. No llama a los métodos de Linux para captura, red, usuarios, firewall, servicios ni hostname, porque esos métodos emiten comandos que ESXi no tiene.

Reimplementa con las herramientas propias de ESXi:

- Usuarios: `esxcli system account add/remove/set`.
- Contraseña de root: `esxcli system account set`.
- DHCP: `esxcli network ip interface ipv4 set --type=dhcp`.
- IP estática y gateway: `esxcli network ip interface ipv4 set` y rutas.
- Hostname: `esxcli system hostname`.
- Hora: `esxcli system ntp set`.
- Firewall: habilitación de rulesets (`sshServer`, `webAccess`, `vSphereClient`, `httpsHostAgent`).
- Apagado y reinicio: `esxcli system shutdown`, entrando antes en maintenance mode.

Durante la captura desmonta los NFS, borra las cuentas de usuario, resetea la contraseña de root y deja habilitado el ruleset de SSH. Al cargar verifica las interfaces VMkernel, sincroniza la hora y fija el hostname público.

### 4.2 Aprovisionamiento del guest anidado

En `VMware.pm`:

- Agrega los parámetros de virtualización anidada (`vhv.enable` y relacionados) cuando el host los soporta, salvo que la variable `disable_nested_vhv` los desactive.
- Usa PVSCSI para los guests ESXi anidados.
- En la captura solo fuerza el formato `2gbsparse` cuando el repositorio no está en el datastore del host ESXi; forzarlo ahí producía imágenes que no arrancaban.
- El filtro de discos adicionales contempla el delta del snapshot (`_adddiskN-000001.vmdk`), que antes abortaba la captura.
- El apagado y el reinicio entran en maintenance mode; sin eso ESXi rechaza apagarse y se pierde el estado de hostd.

### 4.3 Flujo de dos NICs

Se eliminaron los overrides que colapsaban la red pública y la privada en una sola interfaz. Vuelve la lógica base:

- NIC privada: la que recibe IP privada por DHCP del management node.
- NIC pública: la otra, con IP estática fijada durante la carga.

Además, el nodo expone un portgroup para que el alumno cree sus propias VMs desde el Host Client.

### 4.4 Identidad de red y multi-instancia

Problema: el clon de un ESXi anidado conserva las MAC de sus interfaces VMkernel (vmk0 y vmk1) tal como estaban en la imagen. Como el DHCP entrega la IP privada según la MAC, todos los clones piden la misma IP y solo el primero queda accesible.

Solución: el hook `vcl-vmk0-identity.sh` se instala en `/etc/rc.local.d/` y se ejecuta en cada arranque. Empareja vmk0 con vmnic0 y vmk1 con vmnic1; si la MAC no coincide con la del NIC del clon, recrea la interfaz con esa MAC y vuelve a pedir DHCP. Es idempotente y, si no puede determinar el portgroup, no toca la interfaz.

El hook se empaqueta como `/bootbank/vclhook.tgz` y se agrega a `boot.cfg`. En ESXi 8 el contenido de `/etc` se reconstruye en cada arranque, así que un archivo nuevo en `/etc/rc.local.d/` no sobrevive a un reinicio; el módulo de arranque sí.

### 4.5 Base de datos

- Módulo `os_esxi` que apunta a `VCL::Module::OS::Linux::ESXi`.
- Sistemas operativos `esxi4.1` (kickstart) y `vmwareesxi` (VMware).
- Método de conexión `vSphere` (Host Client y vSphere) mapeado a esos sistemas operativos.
- RAM mínima de 4096 MB para los sistemas operativos de ESXi.

## 5. Verificación

El ciclo completo se verificó en el laboratorio: captura de la imagen de un ESXi anidado, reserva y conexión al host. La multi-instancia se verificó levantando dos nodos desde la misma imagen, cada uno con su propia IP.

## 6. Pendientes

- Desplegar sobre el ESXi físico (Dell) cuando el profesor lo autorice.
- Generalizar la identidad de red en la etapa de captura; hoy el hook resuelve los clones, pero queda un ajuste pendiente para el caso de la captura.
- La documentación de instalación del hook está en `managementnode/etc/vcl/esxi-image/README.md`.
