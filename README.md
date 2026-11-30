# Sociedad Full Metales MB SPA — Sitio Web Oficial

Sitio web estático moderno desarrollado con **Astro** y **Tailwind CSS** para **Sociedad Full Metales MB SPA** (fundada por don **José Marcelo Macaya Díaz**, Maestro Soldador con más de 30 años de experiencia).

## Estructura del Proyecto

```text
├── public/
│   ├── _headers              # Cabeceras de seguridad HTTP (CSP, HSTS, X-Frame-Options) y caché para Cloudflare Pages
│   ├── img/                  # Imágenes optimizadas en formato WebP
│   └── videos/               # Videos reales de obra y taller optimizados para web
├── src/
│   ├── components/
│   │   ├── Navbar.astro      # Barra de navegación fija con menú móvil y botón de cotización
│   │   ├── Hero.astro        # Portada principal con insignia SVG 30+ años, portada y video
│   │   ├── Servicios.astro   # Catálogo de 6 especialidades (Industrial, Medida, MIG, TIG, Arco, Reparación)
│   │   ├── Proyectos.astro   # Portafolio interactivo con filtros, galerías de obra y videos en terreno
│   │   ├── Nosotros.astro    # Historia, sello de garantía y perfil de don José Marcelo Macaya Díaz
│   │   ├── Contacto.astro    # Canales directos y generador rápido de cotizaciones (WhatsApp / Correo)
│   │   └── Footer.astro      # Pie de página y botón flotante de WhatsApp
│   ├── layouts/
│   │   └── Layout.astro      # Plantilla base con SEO, URL canónica, OpenGraph y JSON-LD
│   └── pages/
│       ├── index.astro       # Página principal (Landing Page)
│       └── 404.astro         # Página de error 404 personalizada
├── astro.config.mjs          # Configuración de Astro y cabeceras de seguridad en servidor local
├── postcss.config.cjs        # Configuración de PostCSS para Tailwind CSS
├── tailwind.config.mjs       # Paleta de colores industrial y tipografías
└── vercel.json               # Cabeceras de seguridad equivalentes (opcional si se usa Vercel)
```

## Comandos Locales

1. **Iniciar servidor de desarrollo (para ver cambios en vivo):**
   ```bash
   npm run dev
   ```
   Luego abre `http://localhost:4321` en tu navegador.

2. **Generar versión final estática para producción:**
   ```bash
   npm run build
   ```
   El sitio estático compilado se guardará en la carpeta `dist/`.

## Despliegue Gratis en Cloudflare Pages (Uso Comercial Permitido y Ancho de Banda Ilimitado)

1. Crea una cuenta gratuita en [dash.cloudflare.com](https://dash.cloudflare.com).
2. Ve a **Workers & Pages** → **Create** → **Pages**.
3. **Opción A (Desde GitHub):** Conecta tu repositorio y configura:
   - **Framework preset:** `Astro`
   - **Build command:** `npm run build`
   - **Build output directory:** `dist`
4. **Opción B (Subida Directa / Direct Upload sin GitHub):**
   - Ejecuta `npm run build` en tu computador.
   - En Cloudflare Pages elige **Upload assets**, pon de nombre `fullmetalesmb` y arrastra la carpeta `dist/`.
5. También puedes desplegar desde la terminal con:
   ```bash
   npx wrangler pages deploy dist --project-name=fullmetalesmb
   ```
