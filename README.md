# Mar Blanco - Página Web 

Sitio web multipágina desarrollado para **Mar Blanco**, una blanquería ubicada en Munro (Vicente López). El proyecto reúne el catálogo organizado por rubros, información de medios de pago, canales de consulta, un carrito de compras con envío del pedido por WhatsApp y una herramienta interactiva de combinación de colores para ambientes mediante una API pública.

---

## Tecnologías y Arquitectura

* **HTML5:** Estructura multipágina interconectada (`index.html`, rubros de catálogo y páginas informativas/de contacto).
* **CSS3:** Hoja de estilos personalizada (`recursos/style.css`) con diseño responsivo, clases auxiliares propias y separación de estilos respecto del marcado.
* **Bootstrap 5.3.3:** Sistema de grillas (`container`, `row`, `col`), componentes de interfaz y clases de utilidad para espaciado y disposición.
* **JavaScript:** Lógica en `recursos/funciones.js` para el buscador en tiempo real, gestión del carrito y armado del mensaje de WhatsApp, navegación/menús y consumo asíncrono de API pública con `fetch` y `async/await` (incluyendo manejo de errores con `try / catch`).

---

## Funcionalidades Principales

* **Catálogo por Rubros y Subcategorías:** Organización de productos por categorías y líneas temáticas, con acceso rápido desde la navegación y los menús laterales.
* **Buscador en Tiempo Real:** Filtrado dinámico de productos en pantalla mientras se escribe, manteniendo visibles las secciones de utilidad como el combinador de colores.
* **Carrito de Compras y Pedido por WhatsApp:** Selección de productos, ajuste de cantidades/eliminación y generación de un resumen listo para enviar directo al WhatsApp del local.
* **Combinador de Colores (The Color API):** Herramienta interactiva accesible desde un botón discreto en el menú lateral y ubicada al final de la sección para no entorpecer el catálogo; consulta en tiempo real **The Color API** vía `fetch` y `async/await`, procesa el JSON y renderiza dinámicamente las muestras de color en el DOM según el tono base seleccionado.
* **Medios de Pago y Contacto:** Secciones dedicadas a formas de pago, descuentos, información del local y contacto directo.

---

## Estructura del Repositorio

```text
Mar_Blanco_web/
├── img/                   # Imágenes del catálogo, logos, íconos y recursos gráficos
├── recursos/
│   ├── style.css          # Estilos personalizados del sitio
│   └── funciones.js       # Lógica de interacción, carrito, buscador y consumo de API
├── index.html             # Página de inicio
├── ambiente.html          # Sección Ambiente
├── bano.html              # Sección Baño
├── cocina.html            # Sección Cocina
├── decoracion.html        # Sección Decoración
├── dormitorio.html        # Sección Dormitorio
├── infantil_bebe.html     # Sección Infantil y bebé
├── beneficios_pagos.html  # Medios de pago y promociones
├── quienes_somos.html     # Acerca de Mar Blanco
├── contacto.html          # Contacto y ubicación en Munro / Vicente López
└── README.md              # Documentación general y técnica del proyecto