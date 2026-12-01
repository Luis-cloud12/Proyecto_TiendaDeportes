# Proyecto_TiendaDeportes
FitStyle (Stardust Crusaders) — Tienda Web de Ropa Deportiva

Aplicación web interactiva de comercio electrónico orientada a la exploración, selección y compra de ropa, calzado y accesorios deportivos, desarrollada como Proyecto Integrador Individual para las materias de Aplicación Web y Análisis y Diseño de Software.

Autor: Luis Amauri Alejandres Miranda

Repositorio: https://github.com/Luis-cloud12/Proyecto_TiendaDeportes

Sitio en producción (Vercel): (Pega aquí tu enlace público de Vercel al finalizar el despliegue)

Tecnologías Utilizadas

HTML5: Estructuración semántica de secciones (header, nav, aside, main, section, article, table, form, footer) y atributos personalizados data-*.

CSS3: Maquetación responsiva con CSS Grid y Flexbox, variables nativas en :root, tema claro/oscuro (body.dark), transiciones suaves para el panel lateral y consultas @media para computadoras, tabletas y teléfonos móviles.

JavaScript (ES6+): Renderizado dinámico del catálogo, búsqueda y filtrado en tiempo real, gestión del carrito en pantalla lateral, cálculo automático de subtotales y cupones, validaciones de formularios, notificaciones flotantes y persistencia de datos mediante localStorage.

Git y GitHub: Control de versiones y alojamiento del código fuente.

Vercel: Despliegue continuo en la nube con certificado SSL.

Funcionalidades Implementadas (Segunda Etapa)

Catálogo Dinámico de 13 Productos con Buscador, Categorías y Tallas:

Filtrado en tiempo real por palabras clave o categoría (Playeras, Pantalones, Sudaderas, Calzado, Accesorios) y selector de talla adaptado automáticamente al tipo de artículo (S–XL para ropa, 25 MX–28 MX para calzado y Unitalla para accesorios).

Sistema de Favoritos Persistente (localStorage):

Permite marcar o desmarcar prendas de interés (♡ Favorito / ♥ Favorito), visualizar el contador global y activar el filtro exclusivo Solo Favoritos.

Carrito de Compra en Pantalla Lateral (Side Drawer) y Cupón Promocional:

Panel lateral deslizable accesible desde la barra superior que desglosa los artículos por producto y talla, permite eliminar filas individuales y aplica el código promocional RUN20 (20 % de descuento) recalculando el total al instante.

Proceso de Pago con Generación de Folio y Cancelación de Pedidos:

Formularios validados dentro del carrito lateral para confirmar pagos (generando un folio único FS-XXXX) y gestionar cancelaciones por número de folio.

Libreta de Direcciones de Envío (Registro y Eliminación):

Permite registrar múltiples domicilios con alias y código postal de 5 dígitos, eliminarlos y seleccionarlos desde un menú desplegable al realizar el pago.

Historial de Pedidos, Estadísticas, Cuenta de Usuario y Notificaciones:

Panel con cuatro indicadores calculados automáticamente (Pedidos Totales, Pedidos Activos, Cancelados y Total Invertido), registro e inicio de sesión persistente en la barra superior y avisos emergentes (toasts) en cada acción.

Estructura del Proyecto

Proyecto_TiendaDeportes/
├── index.html      # Estructura principal, carrito lateral y lógica JavaScript
├── estilos.css     # Estilos visuales, modo oscuro/claro y diseño responsivo
├── img/            # Imágenes de portada y productos del catálogo
└── README.md       # Documentación del repositorio
