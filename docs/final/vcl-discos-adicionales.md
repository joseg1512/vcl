# Discos adicionales en imágenes (fase 1)

**Estado:** implementado (fase 1).
**Ámbito:** almacenamiento adicional en las imágenes de VCL.

## 1. Contexto

En VCL, una imagen se compone de un disco con el sistema operativo y de los parámetros de hardware con los que se carga (memoria, núcleos, red). Cuando un usuario reserva esa imagen, VCL crea una máquina virtual y le adjunta ese disco.

Ese esquema no permitía dar almacenamiento extra al usuario. En un laboratorio con ESXi anidado, el estudiante necesita discos adicionales dentro de su máquina para crear datastores y alojar sus propias máquinas virtuales. La petición fue poder definir, por imagen, discos adicionales vacíos que se adjunten al cargar la reserva.

## 2. Resumen

Se implementó la primera fase: cada imagen puede definir hasta diez discos adicionales, con su tamaño en gigabytes, desde la pantalla de administración de imágenes. Al cargar la reserva, el aprovisionador crea esos discos vacíos y los adjunta a la máquina, tanto en hosts ESXi como en hosts KVM. Los discos son efímeros: se crean vacíos en cada carga y no forman parte de la imagen capturada.

La segunda fase prevista (crear automáticamente un datastore VMFS dentro de un ESXi anidado) no se implementó, por decisión del responsable del proyecto.

## 3. Alcance

Incluido:

- Definición de hasta diez discos adicionales por imagen, con tamaño en gigabytes.
- Interfaz de administración para activarlos, configurarlos y eliminarlos.
- Almacenamiento del modelo en la base de datos.
- Creación y adjunto de los discos en los aprovisionadores VMware y KVM/libvirt.
- Exclusión de los discos adicionales durante la captura de la imagen.

No incluido:

- Creación automática de un datastore VMFS dentro del ESXi anidado (fase 2).
- Persistencia de datos entre reservas: los discos se recrean vacíos en cada carga.

## 4. Módulos modificados o creados

| Archivo | Función |
|---|---|
| `managementnode/lib/VCL/DataStructure.pm` | Lectura del modelo de discos adicionales de la imagen. |
| `managementnode/lib/VCL/Module/Provisioning/VMware/VMware.pm` | Creación y adjunto de discos en hosts ESXi. |
| `managementnode/lib/VCL/Module/Provisioning/libvirt.pm` | Creación y adjunto de discos en hosts KVM. |
| `managementnode/lib/VCL/Module/Provisioning/libvirt/KVM.pm` | Detalle del adjunto en KVM. |
| `managementnode/lib/VCL/utils.pm` | Utilidades de cálculo de espacio y validación. |
| `mysql/vcl.sql`, `mysql/update-vcl.sql` | Tabla de discos adicionales por imagen. |
| `web/.ht-inc/image.php` | Interfaz de configuración en la administración de imágenes. |
| `web/.ht-inc/utils.php` | Soporte del guardado y la validación. |
| `web/js/resources/image.js` | Lógica de la interfaz de discos adicionales. |
| `web/js/nls/es_CR/messages.js`, `web/locale/po_files/es_CR/vcl.po` | Textos en español. |
| `web/css/vcl.css` | Estilos de la sección de discos adicionales. |

## 5. Detalle

### 5.1 Modelo de datos

Los discos se guardan en una tabla propia asociada a la imagen, no en columnas fijas ni en un campo de texto. Cada fila representa un disco con su tamaño. Si la imagen no tiene filas, se comporta como antes: un solo disco de sistema operativo. Desmarcar la opción elimina las filas.

### 5.2 Interfaz de administración

En la edición de una imagen, dentro de las opciones avanzadas, hay una casilla para activar los discos adicionales. Al activarla se pueden definir hasta diez discos con su tamaño. La validación de los valores se hace en el servidor, igual que el resto de los parámetros de hardware de la imagen.

### 5.3 Aprovisionamiento

Cada aprovisionador crea los discos en el formato que corresponde a su hipervisor: discos delgados en VMware y discos copy-on-write en KVM. Los discos se crean al cargar la reserva y se adjuntan a la máquina con el controlador de disco correspondiente. Como se crean vacíos en cada carga, no conservan datos de una reserva a otra.

### 5.4 Captura

La captura de la imagen ignora los archivos de los discos adicionales, para que no se confundan con el disco del sistema operativo. También contempla el archivo temporal que VMware genera durante una instantánea, que antes hacía abortar la captura.

## 6. Verificación

La funcionalidad se implementó y se verificó en el laboratorio con discos delgados: la imagen define los discos, la reserva los crea vacíos y la captura los excluye correctamente.

## 7. Pendientes

- Fase 2 (creación automática del datastore VMFS dentro del ESXi anidado): no solicitada y no implementada.
