# SK8ASKATE: antes y después

**Base:** plantilla gratuita KOPPEE (cafetería) de [HTML Codex](https://htmlcodex.com), licencia CC BY 4.0 (`LICENSE.txt`, `READ-ME.txt`).
**Resultado:** tienda online de skates y fingerskates en español.

La licencia permite usarla y modificarla, pero exige conservar el enlace de crédito a HTML Codex. Esta rama lo devuelve al pie de todas las páginas y añade `scripts/verificar-credito.sh` para comprobarlo.

## Qué se personalizó

| Parte | KOPPEE (antes) | SK8ASKATE (después) |
| --- | --- | --- |
| Marca y título | "KOPPEE", "Coffee Shop HTML Template" | "SK8ASKATE", "Skates & Fingerskates para trves", favicon propio |
| Idioma | Inglés | Español (`lang="es"`) |
| Paleta | Tonos café sobre crema | Verde (#27ae60) sobre negro (#0e0e0e), definida en un bloque `<style>` por página |
| Portada | "We Have Been Serving COFFEE since 1950" | "Tu tienda online de Skates & Fingerskates", "Rodando contigo desde 2025" |
| Sobre nosotros | "Serving since 1950", historia y visión de cafetería | "Pasión sobre ruedas", historia y visión de la tienda, tres valores |
| Servicios | Servicios de cafetería | Personalización de skates, envíos, asesoría a principiantes, repuestos |
| Menú | "Menu & Pricing" de bebidas | Catálogo en tres grupos (skates completos, fingerskates, accesorios) con 6 productos y precios |
| Ofertas y reservas | "50% OFF", formulario "Book Your Table" | Eliminados: la tienda vende por redes |
| Testimonios | Carrusel de clientes | Eliminado |
| Navegación | Home, About, Service, Menu, Pages, Contact | Inicio, Sobre nosotros, Servicios, Catálogo |
| Pie | Datos de ejemplo, "Designed by HTML Codex" | Instagram, X, WhatsApp, TikTok, horario; crédito a HTML Codex restaurado en esta rama |

## Lo que se terminó en diciembre de 2026

- `contact.html` ya es una página de SK8ASKATE (antes seguía titulada KOPPEE) y el formulario PHP se cambió por WhatsApp y correo, porque GitHub Pages no ejecuta PHP.
- Imágenes redimensionadas: la portada pasó de 17,3 MB a 1,2 MB en archivos propios.
- Cada producto del catálogo tiene "Pedir por WhatsApp" con el mismo enlace del pie.
- Accesibilidad: un `<h1>` por página, `<main>`, `<footer>`, enlace "Saltar al contenido", foco visible, nombres en los iconos sociales y contraste corregido. axe-core no marca ningún fallo en móvil ni en escritorio.
- jQuery 3.4.1 y Bootstrap 4.4.1 se sirven desde `lib/` (licencia MIT incluida), sin depender de StackPath; Font Awesome se carga una sola vez (6.5).
- Título, descripción y Open Graph propios en cada página para compartir por WhatsApp.

## Pendiente

- La segunda foto del carrusel mide 740×415 y se ve borrosa en pantallas grandes; hace falta una foto propia más grande.
- La fuente "Bebas Neue" se pide en el catálogo pero no se carga, así que se ve la sans de respaldo.

## Antes de usarlo como muestra pública

- Confirmar de quién son las fotos de `img/` y si los dueños de la marca SK8ASKATE autorizan mostrarla.
- El pie muestra un teléfono y un correo de la tienda; confirmar que pueden seguir visibles.
- El dominio del archivo `CNAME` no respondió el 24/12/2026; no se ha comprobado que esté activo.
