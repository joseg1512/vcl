# Pendientes y trabajo no implementado

**Estado:** documento de referencia del estado del proyecto.
**Ámbito:** lo que falta para producción y lo que quedó en planeamiento.

## 1. Contexto

Los otros documentos describen las funcionalidades que ya están en el código de VCL. Este documento hace lo contrario: separa lo que falta, lo que quedó en planeamiento y lo que depende de infraestructura que todavía no está disponible. Su objetivo es que el estado real del proyecto quede claro antes de la salida a producción.

## 2. Funcionalidades implementadas

Para referencia, estas son las funcionalidades que ya están en VCL y tienen su propio documento:

- Soporte de ESXi anidado (captura, reserva, red de dos NICs e identidad de clones).
- Firewall del botón Connect para Linux, con modos `button` e `ip_range`.
- Tema web NAC.
- Discos adicionales en imágenes (fase 1).

## 3. Correcciones pendientes de integración

- Robustez del análisis de la salida de iptables en el firewall de Linux: cuando el nombre de una cadena llega con espacios o saltos de línea, el análisis puede fallar. La corrección está desarrollada, pero todavía no está integrada en la rama principal.
- Generalización de la identidad de red en la captura de ESXi: el mecanismo actual resuelve los clones, pero falta un ajuste para el caso en que la imagen se captura con una identidad concreta.

## 4. Planeado, sin código

- Firewall para Windows. El firewall de VCL en Windows se configura con otro mecanismo (reglas de sistema), distinto de iptables. El plan existe, pero no está implementado: hoy los modos de conexión solo afectan a Linux.
- Captura de Windows 11 y Windows Server 2025. VCL no reconoce esas versiones: faltan los módulos de sistema operativo para esas versiones, el reconocimiento en el despacho de módulos y las entradas correspondientes en la base de datos. El mecanismo de captura con Cygwin sí es compatible; la limitación está en VCL.
- Captura de FreeBSD. No existe módulo de sistema operativo para FreeBSD. La captura de disco es genérica y podría reutilizarse, pero el módulo, las entradas de base de datos y la imagen base no están hechos.
- Firewall específico de ESXi. El análisis concluyó que no requiere cambios: ESXi ya abre sus reglas a cualquier dirección al conectar. Queda como trabajo opcional restringir ese acceso a un rango.

## 5. Pendiente de infraestructura

- ESXi sobre el servidor físico (Dell). El despliegue sobre hardware real está pendiente de autorización. La versión simulada en el laboratorio ya se validó.
- Pruebas exhaustivas previas a producción. El profesor pidió una campaña de pruebas completa antes de la salida a producción; está programada para después de cerrar los puntos anteriores.

## 6. Observación para producción

El módulo de Ubuntu de VCL configura la red con el esquema clásico de interfaces, pero las versiones recientes de Ubuntu usan otro gestor de red. La captura y el aprovisionamiento funcionan igual, pero conviene que el módulo reconozca el esquema nuevo para no depender de que el archivo clásico exista. No es un bloqueo, sino una mejora de compatibilidad a futuro.
