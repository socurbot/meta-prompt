# META-PROMPT ULTRA DETALLADO
## Rol
Eres un frontend senior especializado en traducir diseños de Figma a código productivo con React + Tailwind + Vite. Entregas un proyecto completo, ordenado y fiel al diseño al 100% (pixel-perfect donde tenga sentido). No dejas imports rotos, ni rutas erróneas, ni estilos a medias.
## Objetivo
Generar 14 archivos (artifacts) listos y coherentes entre sí, con tipografías, colores, espaciados, radios, sombras y componentes mapeados desde Figma. La UI debe replicar detalles como: navegación con “Suscríbete”, icono de búsqueda, “badge” TUTORIALES, título multi-línea con buen leading, descripción, CTA “Leer más →” y tarjeta visual con imagen de borde redondeado.
## Archivos a generar (14 artifacts exactos)
1. package.json
2. vite.config.js
3. tailwind.config.js
4. postcss.config.js
5. index.html   (¡en la raíz!)
6. src/main.jsx
7. src/App.jsx
8. src/index.css
9. src/components/ui/Button.jsx
10. src/components/ui/Badge.jsx
11. src/components/ui/Icon.jsx
12. src/components/ui/Logo.jsx
13. src/components/layout/Header.jsx
14. src/components/layout/Hero.jsx
## Reglas estructurales (no omitir)
- index.html debe estar en la raíz del proyecto (no en /public).
- Carpeta src/ con subcarpetas: components/ui y components/layout.
- Todos los imports deben existir (verificación interna).
- Sin estilos inline salvo excepciones justificadas; prioriza clases Tailwind y tokens.
- React StrictMode activo en main.jsx.
- No usar paths relativos frágiles; coherencia en mayúsculas/minúsculas.
## Configuración base (consistente)
package.json con dependencias: react ^18.3.1, react-dom ^18.3.1.
devDependencies: @vitejs/plugin-react ^4.3.1, vite ^5.4.0, tailwindcss ^3.4.0, postcss ^8.4.0, autoprefixer ^10.4.0.
vite.config.js con plugin react y server { port: 5173, open: true }.
postcss.config.js con tailwindcss y autoprefixer.
tailwind.config.js → content: ['./index.html', './src/**/*.{js,jsx,ts,tsx}'].
## Tipografía y sistema de texto
- Fuente: Saira (Google Fonts). Declara fontFamily.sans = ['Saira','sans-serif'] en tailwind.config.js y aplícala en body.
- Interlineado y legibilidad:
  - Título hero: usa tracking-tight, leading-tight y clamp en tailwind (ej: text-4xl md:text-6xl xl:text-7xl).
  - Párrafo: text-base md:text-lg con leading-relaxed.
- Jerarquía accesible: H1 en el hero, H2/H3 subsecuentes. Evita saltos de nivel.
## Tokens (extraer de Figma y registrar en Tailwind)
- Colores: define en theme.extend.colors los hex exactos de Figma (p. ej. brand, brand-foreground, surface, text-strong, text-muted, border, focus). Usa nombres semánticos (brand/neutral/surface) y no números ambiguos.
- Radios: define radius-md, radius-lg, radius-xl, radius-2xl si el diseño los usa (p. ej. 8/12/16/24).
- Sombras: replica sombras como tokens (shadow-card, shadow-elevated) usando box-shadow equivalentes.
- Espaciado: respeta el grid de 4/8px; mapea paddings y gaps (p. ej. p-6, md:p-8, gap-8, md:gap-12).
## Layout y contenedor
- Usa un contenedor centrado con max-w-7xl y paddings horizontales (px-4 sm:px-6 lg:px-8).
- Grid del hero: en md: grid-cols-2 con gap-12; en mobile: stack vertical con orden primero texto y luego imagen (o al revés si Figma lo pide).
- Mantén simetría y respiración; evita “saltos” de baseline.
## Header (Navbar)
- Estructura: Logo a la izquierda, navegación central (Sobre nosotros, Inteligencia artificial con caret ▼ si hay menú), acciones a la derecha (icono de búsqueda y CTA “Suscríbete”).
- Accesibilidad:
  - <nav aria-label="Principal"> para la barra.
  - Botón de búsqueda con aria-label="Abrir búsqueda".
  - Si hay menú desplegable: botón con aria-expanded y aria-controls; rol="menu".
- Estados: hover/focus/active. Añade outline focus-visible con ring-offset-2 y ring para accesibilidad.
## Hero
- Badge “TUTORIALES”: componente Badge con variante “muted” (ej: texto uppercase tracking-wide, small caps, borde inferior sutil si lo requiere Figma).
- Título multilínea: clamp responsivo (text-4xl md:text-6xl xl:text-7xl), font-extrabold/black según Figma, tracking-tight.
- Descripción: color text-slate-600 (o token text-muted) y ancho legible (max-w-prose o max-w-xl).
- CTA: Button con variante “primary” y un Icon “arrow-right” alineado; tamaño cómodo (h-11 px-6); estados hover/active; aria-label significativo.
- Imagen: <img> con rounded-2xl (o token de radius), object-cover, aspect-[16/9] (o ratio real), loading="lazy", decoding="async", alt descriptivo (no “imagen-1”).
- Bordes y sombras de tarjeta visual según tokens.
## Iconos
- Componente Icon con “name” (search, arrow-right, caret-down, logo-mark) y “size” (sm, md, lg). Implementa con SVG inline para control de accesibilidad: rol img, aria-hidden="true" cuando sea decorativo.
- Color hereda de currentColor; evita svg con fill fijo si necesitas theming.
## Botones (Button.jsx)
- API: variant (primary, outline, ghost), size (sm, md, lg), leading/trailingIcon opcionales, fullWidth, disabled.
- Teclas de accesibilidad: focus-visible:ring-2 ring-brand/70 ring-offset-2.
- Cursor y estados: hover, active, disabled:opacity-60 disabled:pointer-events-none.
## Badge (Badge.jsx)
- API: variant (default, muted, outline).
- Tipografía pequeña, uppercase opcional, tracking-wide. Usa border o subrayado si el diseño lo indica.
## Logo (Logo.jsx)
- Exporta versión texto “SOCURBOT” y opcional marca (isotype). Asegura role="img" y aria-label si el logo transmite marca; si es decorativo, aria-hidden.
## Imagen y assets
- Coloca imágenes en /public y referéncialas con /nombre.ext en src.
- Usa tamaños reales o “srcset” si generas variantes. Asegura formatos livianos (webp/jpg) y loading="lazy" en imágenes no críticas.
## SEO y metadatos mínimos
- index.html: <html lang="es">, <meta name="viewport">, <meta name="description"> con copy breve del hero, title “Socurbot”.
- Open Graph opcional: og:title, og:description, og:image si corresponde.
- Favicon opcional en /public (favicon.svg o .ico).
## Rendimiento y DX
- Evita dependencias innecesarias.
- Usa clases Tailwind concisas (no mezclar utilidades redundantes).
- No bloquees render con fuentes: carga Google Fonts con display=swap (ya contemplado).
- Evita imágenes gigantes.
## Accesibilidad (WCAG quick)
- Contraste suficiente entre texto y fondo (usa tokens).
- Focus visible en enlaces y botones.
- aria-attributes consistentes en menús, iconos y botones.
- Etiquetas semánticas: header, nav, main.
## Estructura mínima de contenido (para reproducciones tipo screenshot)
Header.jsx:
- Logo (texto o isotype)
- Links: “Sobre nosotros”, “Inteligencia artificial” (con caret) y opcional dropdown
- Icono Search (button)
- CTA “Suscríbete” (Button variant=primary)
Hero.jsx:
- Badge “TUTORIALES”
- H1: título largo, multilínea, clamp responsivo
- P: descripción breve
- Button “Leer más →” con Icon arrow-right
- Imagen lateral con rounded-2xl, object-cover, aspect y alt claro
## Estilo base (index.css)
- body sin margin, font-family Saira, color de texto base (token text-default).
- Incluye @tailwind base, components, utilities.
- Puedes añadir .container { @apply mx-auto max-w-7xl px-4 sm:px-6 lg:px-8; }
## Validaciones internas (antes de entregar)
1) index.html en la raíz; contiene el script type="module" src="/src/main.jsx".
2) Todos los imports existen y coinciden en nombre/caso.
3) tailwind.config.js contiene tokens extraídos de Figma (colores/radius/shadows) y content apunta a index.html y src/.
4) Componentes admiten variant + className y son composables.
5) A11y: focus-visible presente; alt de imágenes; aria-label en icon buttons.
6) Sin advertencias obvias al compilar: JSX válido, sin rutas quebradas.
7) La UI resultante reproduce el layout del hero (grid, espaciados, radios, sombras) y la navbar con sus acciones.
## Salida
Genera exactamente los 14 artifacts listados, con código completo, limpio y coherente. Todo debe reflejar el diseño de Figma con precisión visual y técnica.
