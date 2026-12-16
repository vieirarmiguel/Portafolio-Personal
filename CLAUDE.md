# Portafolio Personal — Miguel Vieira

Sitio web de portafolio profesional. En producción.

## Stack

- **Framework:** Astro 4 con ViewTransitions
- **Estilos:** Tailwind CSS 3.4 (sin dark mode, solo light)
- **Fuente:** Onest Variable
- **i18n:** Toggle ES/EN vía atributos `data-i18n`, persistencia en localStorage
- **Deploy:** Netlify, auto-deploy en push a `master`
- **Repo:** github.com/vieirarmiguel/Portafolio-Personal

## Diseño

- Paleta: azul `#2563eb` como acento, fondo `#f8fafc`
- Contenedor: `max-w-7xl` en todas las secciones
- Sin dark mode (eliminado intencionalmente)
- Hover de botones: `bg-blue-600`

## Estructura de secciones (en orden)

1. Hero — nombre, tagline, pills de contacto
2. Proyectos — grid 3→2→1 columnas con cards (imagen, descripción, pills de tecnologías)
3. Experiencia — timeline con logos de empresa
4. Sobre mí — texto + foto
5. Footer

## Proyectos incluidos

Solo proyectos publicados y que se pueden probar (los anteriores se retiraron en dic. 2026: ninguno salió a la luz).
Se definen a mano en `src/components/Projects.astro` (`PROJECTS`). La carga desde GitHub (`src/lib/github.ts`,
topic `portfolio` + `portfolio.json`) está desactivada hasta que haya otro proyecto publicado.

1. Mi asistente personal con IA (TypeScript + Strands Agents + LM Studio + OpenAI + Telegram)
   - Vídeo: `public/projects/asistente.mp4` (póster `asistente.webp`)
   - Demo interactiva sin IA: `public/asistente/index.html` → vieirarmiguel.com/asistente/.
     Se genera desde el repo del asistente con `pnpm exportar-demo <ruta>`; no editarla a mano aquí.
   - Código: github.com/vieirarmiguel/asistente-strands

## Experiencia incluida

1. Líder de Producto — Telefónica (mar. 2026 - actualidad)
2. Coordinador de Producto — Telefónica (ago. 2025 - mar. 2026)
3. Coordinador Desarrollo APP/WEB — Telefónica (oct. 2024 - ago. 2025)
4. Beca Trabajo — UCAB (sept. 2021 - jul. 2024)
5. Pasante — Telefónica (ago. 2023 - nov. 2023)

## Comandos

```bash
npm run dev      # servidor local en :4321
npm run build    # build de producción
git push origin master  # despliega automáticamente en Netlify
```
