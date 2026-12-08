# Lilo Celis — Nueva Colección ✦

Sitio web estático de la **Nueva Colección** de Lilo Celis (joyas): collares, aretes y
pulseras. Diseño claro, profesional y de alto impacto. 100% estático: HTML5 + CSS3 +
JavaScript *vanilla*, **sin dependencias, sin build**. Abre con doble clic o en cualquier
hosting.

## Estructura

```
index.html              Página única: aviso, hero, catálogo, "Vende Conmigo", beneficios, nosotras, footer, modales
css/styles.css          Tema claro (marfil + oro champagne), responsive (960 / 720 / 420 px)
js/products-data.js     Catálogo: 93 productos (collares / aretes / pulseras / conjuntos) — Fotos_GC2 + Fotos_GC4
js/app.js               Filtros, modal de producto, stock en LocalStorage, panel admin, WhatsApp
images/                 40 fotos de la colección (Fotos_GC2) + portada.jpg (imagen de presentación)
```

## Características

- **Contenido en español.** Único canal de conversión: **WhatsApp +57 315 298 5298**
  (`https://wa.me/573152985298?text=...` con el nombre exacto del producto).
- **Sin carrito, sin pasarela de pagos, sin backend.**
- Estados de stock visibles: etiqueta verde «✓ Disponible» / roja «✕ Agotado»;
  agotado deshabilita el botón de WhatsApp.
- **Botón "Vende Conmigo"** con contacto de WhatsApp para ventas al mayor.
- SEO básico (meta description, Open Graph, schema.org/Store), accesibilidad (alt, aria,
  foco visible) y performance (lazy-loading, fuentes asíncronas).

## Cómo actualizar productos / precios / stock (3 líneas)

1. **Productos y precios:** edita `js/products-data.js`. Pon el precio en el campo
   `precio: "$ 55.000"` (si lo dejas en `null`, la ficha muestra «Precio por consultar»).
2. **Stock (temporal, en tu navegador):** abre `index.html#admin`, entra con el **PIN 1234**
   y activa/desactiva cada joya. Usa «Exportar JSON» para llevar el estado a otro equipo.
3. **Fotos:** coloca las imágenes en `images/` y usa su ruta exacta en el campo `imagen`.

## Publicar

- **GitHub Pages:** sube la carpeta a una rama `main` y actívala (build: ninguno, carpeta: `/`).
- **Cualquier host estático:** sube la carpeta tal cual. El sitio usa **rutas relativas**,
  así que funciona en cualquier subcarpeta o dominio.
