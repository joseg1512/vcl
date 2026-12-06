# Firewall del botón Connect para computadoras Linux

**Estado:** implementado y validado de extremo a extremo en el laboratorio.
**Ámbito:** firewall de las computadoras Linux durante una reserva.

## 1. Contexto

Cuando un usuario reserva una computadora en VCL, la máquina pasa por varias etapas: se carga la imagen, queda reservada y, cuando el usuario pulsa el botón Connect, VCL le habilita el acceso (por ejemplo, SSH o escritorio remoto) y registra la dirección desde la que se conecta. Esa dirección se guarda como la IP remota de la reserva.

El firewall de la computadora decide desde qué direcciones se puede entrar a esos puertos en cada etapa. En Linux, VCL lo hace con iptables, el cortafuegos estándar del sistema. El comportamiento original de VCL era abrir los puertos únicamente a la dirección exacta que pulsó Connect.

La NAC necesitaba abrir los puertos a un rango de direcciones (por ejemplo, la red del campus o una VPN), no solo a una dirección puntual. Por eso el origen permitido pasó a ser configurable en el archivo de configuración del nodo de gestión, sin tocar el código para cada instalación.

Por indicación del profesor, el firewall usa únicamente iptables: no se usa ufw ni firewalld.

## 2. Resumen

Se agregaron dos claves de configuración en el nodo de gestión: el modo de conexión y el rango permitido. El modo `button` conserva el comportamiento estándar de VCL; el modo `ip_range` abre los puertos de conexión al rango configurado. El módulo de Linux usa siempre iptables y aplica las reglas en cada etapa de la reserva.

## 3. Alcance

Incluido:

- Modos `button` e `ip_range`, configurables sin recompilar ni redesplegar.
- Apertura por rango IPv4, con soporte de red CIDR y de dirección única.
- Aplicación en las etapas de reserva y de conexión, y limpieza en las etapas de cierre.
- Pruebas automáticas del módulo.
- Validación de extremo a extremo en el laboratorio.

No incluido:

- IPv6; el módulo trabaja solo con IPv4.
- Windows; su firewall usa otro mecanismo y no está implementado.

## 4. Módulos modificados o creados

| Archivo | Función |
|---|---|
| `managementnode/etc/vcl/vcld.conf` | Claves de modo y rango, con valores por defecto. |
| `managementnode/lib/VCL/Module/OS/Linux.pm` | Selección del módulo de firewall (solo iptables). |
| `managementnode/lib/VCL/Module/OS/Linux/firewall/iptables.pm` | Generación y limpieza de reglas por etapa. |
| `managementnode/lib/VCL/utils.pm` | Lectura y validación de las claves de configuración. |
| `managementnode/tests/firewall/` | Pruebas del modo, del rango y de las rutas de Ubuntu. |
| `managementnode/tests/run_firewall_tests.sh` | Ejecutor de las pruebas. |
| `docs/firewall-linux-iptables.md` | Documentación de producto de la funcionalidad. |

## 5. Detalle

### 5.1 Modos de conexión

- `button`: es el comportamiento estándar de VCL y el valor por defecto. Antes de que el usuario pulse Connect, la etapa reservada no restringe el origen; al pulsar Connect, la etapa de uso abre los puertos solo a la dirección que se conectó.
- `ip_range`: tanto la etapa reservada como la etapa de uso abren los puertos de conexión al rango configurado. Es el modo pensado para una VPN o una red institucional.

El rango se expresa como una red con máscara (por ejemplo, `192.168.0.0/24`), como una dirección única (que se interpreta como una máscara de un solo host) o como `0.0.0.0`, que abre a cualquier dirección IPv4.

Un valor inválido no impide la reserva: el sistema cae al modo `button` y deja una advertencia en el registro del nodo de gestión. Es importante revisar ese registro si se esperaba un rango, porque el modo de respaldo no avisa en todos los casos.

### 5.2 Etapas y reglas

El módulo crea una cadena de iptables por etapa y una regla en la cadena de entrada que salta a ella:

- Al cargar la imagen, permite el tráfico desde las direcciones del nodo de gestión, para poder administrar la máquina.
- En la etapa reservada, abre los puertos de conexión al origen que corresponda según el modo.
- Al pulsar Connect, reemplaza la cadena de la etapa reservada por la de uso, con el origen del modo.
- Al cerrar la reserva y antes de capturar una imagen, elimina las cadenas para dejar la máquina limpia.

Las reglas se insertan al principio de la cadena de entrada, por encima de las que la imagen pudiera traer.

### 5.3 Configuración

Las claves se leen del archivo de configuración del nodo de gestión al arrancar el demonio, así que un cambio requiere reiniciarlo. En una instalación nueva la plantilla ya trae las claves documentadas; en una actualización hay que agregarlas a mano, porque el actualizador no modifica el archivo de configuración existente. Si faltan, el comportamiento es el estándar, sin error.

Volver al comportamiento original es cambiar el modo a `button` y reiniciar el demonio; no requiere tocar el código.

### 5.4 Requisitos de las imágenes

La imagen debe tener iptables instalado y el módulo del kernel que permite los comentarios en las reglas, que VCL usa para identificar cada regla. También debe tener ufw y firewalld deshabilitados; VCL lo verifica y los desactiva al cargar la reserva, para cubrir imágenes capturadas antes de este cambio.

## 6. Verificación

Se ejecutaron pruebas automáticas del modo, del rango y de las rutas de Ubuntu, y una validación de extremo a extremo en el laboratorio: se capturó una imagen, se reservó, se pulsó Connect y se verificaron las reglas en la máquina invitada. En modo `ip_range`, la regla de uso permitía el rango completo; en modo `button`, solo la dirección que se conectó.

## 7. Pendientes

- Endurecer el análisis de la salida de iptables cuando el nombre de una cadena llega con espacios o saltos de línea; hoy hay un ajuste pendiente para ese caso.
- Firewall para Windows: requiere otro mecanismo y no está implementado.
- IPv6: el módulo trabaja solo con IPv4.
