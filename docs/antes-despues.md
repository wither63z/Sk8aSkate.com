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

## Lo que aún queda de la plantilla

- `contact.html` conserva el título y la barra de KOPPEE y enlaces a `reservation.html` y `testimonial.html`, que no existen. Ninguna página enlaza a `contact.html` desde el menú.
- La cabecera de `menu.html` dice "Menu".
- `mail/contact.php` no funciona en GitHub Pages (no ejecuta PHP).
- `img/carousel-1.jpg` pesa 11 MB y `img/about.png` 5 MB: la portada tarda en cargar en datos móviles.

## Antes de usarlo como muestra pública

- Confirmar de quién son las fotos de `img/` y si los dueños de la marca SK8ASKATE autorizan mostrarla.
- El pie muestra un teléfono y un correo de la tienda; confirmar que pueden seguir visibles.
- El dominio del archivo `CNAME` no respondió el 24/12/2026; no se ha comprobado que esté activo.
