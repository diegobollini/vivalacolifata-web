# Viva La Colifata

Repositorio de la versión estática inicial de https://vivalacolifata.org.

## Origen y propósito

- El sitio original fue construido con WordPress 7.0.3 y Elementor 3.25.11.
- Este repositorio comenzó como un snapshot estático de la web en vivo.
- El objetivo es preservar la identidad visual y convertir la página en un sitio estático ligero, sin agregar frameworks o procesos de build innecesarios.

## Estado actual

- Branch principal: `main`
- Snapshot estático importado y movido al raíz del repositorio.
- Captura de referencia móvil en `docs/screenshots/mobile-preview.png`.

## Estructura principal

- `index.html` — página principal en español
- `en/index.html` — versión en inglés
- `fr/index.html` — versión en francés
- `assets/css/site.css` — hoja única del sitio (ver abajo)
- `assets/fonts/`, `assets/img/` — fuente de íconos del tema, fondo del pie e íconos de la página (192 px y apple-touch de 180 px)
- `favicon.ico` — favicon de 16 y 32 px en la raíz, donde lo buscan los navegadores por defecto
- `wp-content/themes/lalita/js/` — scripts del menú, accesibilidad, volver arriba y estado del stream
- `wp-content/uploads/` — imágenes (WebP) y logo; se conservan las rutas originales porque `og:image` apunta al logo
- `robots.txt`, `sitemap.xml`
- `docs/screenshots/` — capturas de referencia visual

## Cómo previsualizar localmente

```bash
cd vivalacolifata
python3 -m http.server 8000
```

Luego abrir `http://localhost:8000/`.

## Validación del stream

```bash
python3 scripts/check_stream.py
```

La comprobación valida la URL configurada en las tres páginas y confirma que
la señal pública responde como audio de Radio La Colifata.

## Observaciones clave

- La navegación de idioma ya funciona con `index.html`, `en/index.html` y `fr/index.html`.
- No carga jQuery ni el runtime JavaScript de Elementor. La interacción se resuelve con los pequeños scripts del tema para el menú, accesibilidad y regreso al inicio.
- `assets/css/site.css` reúne las 14 hojas que cargaba el snapshot (WordPress, Elementor, Lalita, Madhura e inline), en el mismo orden de cascada y solo con las reglas que coinciden con elementos de las tres páginas, incluido el menú móvil abierto. Es la fuente de verdad: los cambios de estilo se hacen directamente ahí, sin build.
- Google Fonts se pide en una sola hoja, solo con lo que se renderiza: Roboto 400, Roboto Slab 400/600/900 y Rubik 400/700/900.
- Las imágenes del contenido se sirven en WebP. Los botones son WebP sin pérdida; la foto tiene variantes de 300, 768 y 1080 px.
- Peso de la portada (sin el iframe de SoundCloud ni el stream): 17 pedidos y ~310 KB en escritorio, frente a 29 pedidos y ~520 KB del snapshot original.
- Los íconos usan la "Co" del logo (la C amarilla con la o roja) sobre fondo blanco, recortada y limpiada de `cropped-vivalacolifata_logo.png`, que sigue siendo la imagen de `og:image`. Ese logo es de baja resolución (337×149): si aparece un original vectorial o más grande, conviene regenerar los íconos desde ahí.

## Próximos pasos

1. Verificar cada cambio en las tres versiones, en escritorio y móvil, antes de publicarlo desde `main`.
