# Puntaje PWA en Cloudflare Pages

## Opción A: arrastrar y soltar (sin instalar nada)
1. dash.cloudflare.com > Workers & Pages > Create > Pages > Upload assets.
2. Nombre del proyecto (ej. puntaje-cartas) y arrastrá TODO el contenido de esta carpeta.
3. Deploy. Te queda https://puntaje-cartas.pages.dev

## Opción B: terminal
npx wrangler pages deploy . --project-name puntaje-cartas

## Instalar en iPhone
Abrir la URL en Safari > Compartir > Agregar a pantalla de inicio.
Android: menú de Chrome > Instalar app.

## Actualizar
Cambiá index.html, subí de nuevo, y subí el número de CACHE en sw.js (puntaje-v2, v3...).
