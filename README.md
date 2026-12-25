# Casa Nogal (demo)
Requiere Node 20 o superior.

    npm install
    npm run dev       # http://localhost:4321
    npm run build     # genera dist/
    npm run preview

## Editar contenido (src/data)
- products.json: `active`, `featured`, `popular`, `showPrice`, `affiliateUrl`, `cta`, `related` (ids), `gallery` (rutas).
- articles.json: bloques `p`, `h2`, `highlight`, `card`, `button`, `compare`, `note`, `banner`, `list`; usan `id` o `ids`.
- categories.json, tags.json, site-config.json.

## Antes de publicar
Cambia el dominio en astro.config.mjs, reemplaza enlaces, precios, textos e imágenes (usa JPG/WebP optimizados) y pon `demo: false`.
Quita también la etiqueta "precio de ejemplo" en components/Price.astro.

## CMS o panel futuro
No hay backend: se edita el JSON y se vuelve a compilar. Un CMS basado en Git (Decap, TinaCMS) puede editar estos archivos;
para varios usuarios o base de datos, reemplaza las importaciones de utils/products.js y añade autenticación.
