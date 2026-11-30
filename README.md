# Maison Laurent, prototipo de tienda online

Prototipo de e-commerce de cinco vistas para una marca ficticia de ropa francesa, hecho con HTML y Tailwind CSS, sin frameworks de JavaScript.

## Vistas

| Archivo | Vista | Contenido |
|---|---|---|
| `index.html` | Home | Navbar, hero de campaña, nuevos lanzamientos y más vendidos, footer |
| `catalogo.html` | Catálogo | Filtros por categoría y talla, grilla de 20 productos |
| `producto.html` | Producto | Galería, talla, cantidad, precio, descripción con materiales y uso |
| `carrito.html` | Carrito | Tres productos con cantidad editable y resumen con subtotal, IVA y total |
| `checkout.html` | Checkout | Tres pasos: datos personales, dirección de envío y pago con tarjeta |

## Decisiones técnicas

- Tailwind CSS por CDN, sin build ni dependencias.
- Navbar y footer idénticos en las cinco vistas, con enlaces cruzados entre todas.
- Diseño responsivo con las grillas de Tailwind: una columna en móvil, dos en tablet, cuatro en escritorio.
- Accesibilidad: landmarks semánticos, enlace de salto al contenido, `aria-label` en las navegaciones, `aria-labelledby` en las secciones, labels asociados a todos los campos y anillo de foco visible.
- SEO: `title` y `meta description` propios por vista, jerarquía de encabezados con un solo `h1`, y JSON-LD de schema.org tipo `ClothingStore` en el head compartido.

## Flujo de trabajo con Git

Gitflow simplificado con tres niveles de rama:

- `main`: versión estable.
- `dev`: integración de las vistas.
- `feature/*`: una rama por vista.

Cada vista se desarrolló en su propia rama y entró a `dev` por pull request: `feature/home` (PR #1), `feature/catalogo` (PR #2), `feature/producto` (PR #3), `feature/carrito` (PR #4) y `feature/checkout` (PR #5).

## Cómo verlo

    python3 -m http.server 8000

Luego abrir `http://localhost:8000`.

## Autor

Pedro Cuevas Collante, bootcamp de AI Engineering de 4Geeks Academy.

## Auditoría de rendimiento

![Resultado de Lighthouse: Performance 62, Accesibilidad 100, Buenas prácticas 92, SEO 60](pagespeed-result.png)

Medición con Lighthouse en modo móvil, servida desde GitHub Codespaces. El único fallo de SEO es "Page is blocked from indexing", que viene de la cabecera que añade el proxy de Codespaces al dominio de vista previa. La nota de rendimiento también está condicionada por ese entorno y por las extensiones del navegador.
