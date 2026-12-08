# Manuales gratuitos (PDF)

- `manual-*.html` + `base.css`: fuente de cada manual. Para regenerar los PDF en `public/manuales/`:
  `node scripts/manuales/build.mjs` (requiere Playwright con Chromium).
- `enviar-manuales.gs`: Google Apps Script que envía el PDF adjunto al correo del visitante y avisa de cada
  descarga a `info@agcriminalistica.com` (constante `OWNER`).
  Se publica como aplicación web (Implementar → Nueva implementación → Aplicación web, ejecutar como
  "Yo", acceso "Cualquier usuario") y la URL resultante se pone en `SITE.manualsMailer` (`src/data/site.ts`).
  Sin esa URL, la solicitud llega por Web3Forms y el visitante descarga el PDF al instante.
  Este archivo es una copia: el script que se ejecuta vive en Google Apps Script. Al cambiarlo allí, publicar una
  «Nueva versión» de la misma implementación (Implementar → Administrar implementaciones → editar), para que la
  URL no cambie, y actualizar esta copia.
