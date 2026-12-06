# Tema web NAC

**Estado:** implementado y desplegado en el laboratorio.
**Ámbito:** identidad visual de la interfaz web de VCL.

## 1. Contexto

VCL tiene una interfaz web desde la que los usuarios reservan computadoras y los administradores gestionan imágenes y usuarios. La apariencia de esa interfaz se define con temas (también llamados skins): un tema es un conjunto de plantillas, hojas de estilo e imágenes que VCL aplica según la afiliación del usuario. Cambiar de tema no altera el comportamiento del sistema, solo su presentación.

El VCL original usa un tema con el rojo institucional de la distribución. La NAC (Nube Académica Computacional, Universidad de Costa Rica) necesitaba una interfaz con su propia identidad visual, acorde con su paleta y su logotipo.

## 2. Resumen

Se creó un tema llamado `nac` que reproduce la estructura del tema estándar de menús desplegables y reemplaza los colores y el logotipo por los de la NAC. Incluye la paleta institucional, el logotipo oficial, la alineación de la barra superior y los controles de selección con los colores de la marca.

## 3. Alcance

Incluido:

- Paleta de colores NAC/UCR aplicada a la navegación, el encabezado, el pie y los widgets.
- Logotipo oficial en el encabezado y como favicon.
- Alineación de la barra superior y del logotipo con el contenido.
- Controles de selección (botones de opción y casillas) con la paleta NAC.
- Documentación de activación del tema.

No incluido:

- Cambios de funcionalidad o de comportamiento de la aplicación.
- Otros temas; el tema existente sigue disponible.

## 4. Módulos modificados o creados

| Archivo | Función |
|---|---|
| `web/themes/nac/page.php` | Plantilla de la página del tema. |
| `web/themes/nac/css/theme.css` | Hoja de estilos con la paleta y el layout NAC. |
| `web/themes/nac/js/topnav.js` | Comportamiento de la barra de navegación. |
| `web/themes/nac/images/` | Logotipo, favicon e imágenes del tema. |
| `web/themes/nac/README.md` | Guía de activación del tema. |
| `web/.ht-inc/conf-default.php` | Tema por defecto para las páginas sin sesión. |
| `web/.ht-inc/siteconfig.php` | Selección del tema por afiliación. |
| `web/.ht-inc/utils.php` | Utilidades de carga del tema. |

## 5. Detalle

### 5.1 Paleta

El tema usa cuatro colores institucionales: un azul pizarra como color principal de navegación, encabezado y pie; un dorado para las barras y los estados de hover; un amarillo para los resaltados; y un celeste claro para enlaces y acentos puntuales. El rojo del tema original se reemplazó por completo.

### 5.2 Layout y logotipo

La barra superior y el logotipo ocupan el ancho completo y se alinean a la izquierda con el mismo margen que el contenido, en lugar de quedar centrados y dejar un espacio vacío a la izquierda. El logotipo oficial reemplaza al marcador provisional, con fondo transparente para que se vea sobre el encabezado.

### 5.3 Controles de selección

Los botones de opción y las casillas usan el celeste de la NAC como relleno y el azul pizarra como borde cuando están marcados. La barra de widgets del panel principal usa texto blanco para que sea legible sobre el fondo.

### 5.4 Activación

El tema se selecciona por afiliación en la configuración del sitio. Para que las páginas de inicio de sesión y de mantenimiento también lo usen cuando no hay sesión, se define como tema por defecto en la configuración web. La guía completa está en el README del tema.

## 6. Verificación

El tema se desplegó en el laboratorio y fue revisado por el profesor en la primera ronda de retroalimentación; los ajustes de alineación y de controles surgieron de esa revisión.

## 7. Pendientes

- Aprobación final del profesor sobre la versión desplegada.
