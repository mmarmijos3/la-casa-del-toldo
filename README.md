# La Casa del Toldo — Sitio web en HTML5 y CSS3

Sitio web informativo de **Almacenes La Casa del Toldo** (Santo Domingo de los Tsáchilas, Ecuador), empresa dedicada a la importación, fabricación y distribución de productos para el hogar y prendas de vestir.

Proyecto del primer y segundo parcial de **Fundamentos de Sistemas Web** (NRC 32802, PAO 202651) — Universidad de las Fuerzas Armadas ESPE, sede Santo Domingo.

## Integrantes
- Manfred Armijos
- Kevin Párraga

## Versiones
- **v1.x (Unidad 1):** HTML5 semántico puro, sin CSS ni JavaScript.
- **v2.0 (Unidad 2):** estilos CSS con la filosofía *Mobile First*.
- **v2.1:** CSS limitado a los temas vistos en clase, tipografías de Google Fonts e iconos de Tabler Icons.
- **v2.2:** media queries para tableta (768 px) y escritorio (1024 px).

## Diseño (v2.2)
- **Mobile First con media queries:** los estilos base son los del teléfono (una columna) y `@media screen and (min-width: 768px)` y `@media screen and (min-width: 1024px)` los amplían para tableta y escritorio (rejillas de 2, 3 o 4 columnas, logo y lema en una fila). `flex-wrap`, `min()` y `clamp()` suavizan los tamaños entre esos puntos.
- **Identidad:** blanco y negro de alto contraste; el azul del logotipo, oscurecido a `#1f6fb2` para cumplir WCAG AA (5,28:1), marca enlaces y botones. Tipografías de Google Fonts: **Lora** en títulos (serif, como el logotipo) y **Open Sans** en el texto.
- **Buenas prácticas:** variables CSS, una hoja común (`base.css`) y una por página, foco visible, enlace para saltar al contenido, página actual marcada (clase `activo` y `aria-current`), tablas desplazables sin desbordar la página y mapas/video con `aspect-ratio`.
- Validado con el W3C Markup Validation Service y el W3C CSS Validator.

## Estructura
```
index.html              Página de inicio
pages/nosotros.html     Quiénes somos, misión, visión, valores y sucursales
pages/productos.html    Categorías (tabla) y productos destacados
pages/galeria.html      Imágenes y video de TikTok (iframe)
pages/contacto.html     Sucursales, mapas (iframe) y formulario
styles/base.css         Estilos comunes (variables, encabezado, menú, tablas, pie)
styles/<página>.css     Estilos propios de cada página
img/                    Imágenes de la empresa
img/iconos/             Iconos SVG (Tabler Icons)
```

## Sitio publicado
https://mmarmijos3.github.io/la-casa-del-toldo/

## Flujo de ramas
| Rama | Uso |
|---|---|
| `main` | Producción (versiones etiquetadas) |
| `test` | Pruebas y validación antes de producción |
| `develop` | Integración de funcionalidades |
| `feature/*` | Una rama por página o funcionalidad |

Cada `feature/*` se integra a `develop` mediante pull request; `develop` pasa a `test` y, tras validar, `test` pasa a `main`.

## Créditos
Información e imágenes: La Casa del Toldo (lacasadeltoldo.com.ec, TikTok @lacasadeltoldo.ec). Uso con fines académicos.

- Iconos: [Tabler Icons](https://tabler.io/icons) (licencia MIT): `phone`, `map-pin`, `brand-whatsapp`, `brand-tiktok` y `check`; solo se cambió el color del trazo.
- Tipografías: [Google Fonts](https://fonts.google.com/) — Lora y Open Sans (SIL Open Font License).
