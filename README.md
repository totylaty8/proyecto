# Proyecto Final Fantasy

Sitio web sobre la saga Final Fantasy, realizado durante el curso de Desarrollo Web de Coderhouse.

## Tecnologías

- HTML5
- CSS3
- SCSS
- Bootstrap 5.3.3
- Google Fonts
- Animate On Scroll (AOS)

## Páginas

- Inicio (`index.html`)
- Sobre mí (`pages/sobre-mi.html`)
- Servicios (`pages/servicios.html`)
- Proyectos (`pages/proyectos.html`)
- Preguntas frecuentes (`pages/faq.html`)
- Contacto (`pages/contacto.html`)

## Última entrega: SEO On-Page y accesibilidad

- Se agregó una meta description específica en el `<head>` de cada página HTML.
- Se mejoraron los títulos de las páginas y se incorporaron términos relacionados con el contenido en títulos, encabezados y textos.
- Se revisó la jerarquía semántica para mantener un único `<h1>` por página y organizar las secciones con encabezados.
- Se agregaron textos alternativos descriptivos a las imágenes.
- Se reemplazaron nombres genéricos de imágenes por nombres descriptivos.
- Se eliminó la página duplicada `pages/sobremi.html`; la página vigente es `pages/sobre-mi.html`.
- Se revisó el contraste de la paleta de colores. Los colores principales de texto y fondo cumplen el contraste mínimo WCAG AA para texto normal.

## Estructura

- `assets/`: imágenes del proyecto.
- `pages/`: páginas internas del sitio.
- `scss/`: archivos fuente de estilos organizados en parciales.
- `styles/styles.css`: hoja de estilos compilada.

## Compilar SCSS

Instalá las dependencias con `npm install` y ejecutá `npm run sass` para compilar `scss/main.scss` en `styles/styles.css`.
