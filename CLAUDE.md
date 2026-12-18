# agcriminalistica.com

Sitio público de AG Criminalística: Astro 7 + three.js, publicado en GitHub Pages.
La academia (aula de pago) es otro repositorio: `maximilianoalonsovolarich/agcriminalistica-academia`
(`academia.agcriminalistica.com`). Los dos se trabajan igual (ver «Cómo se entregan los cambios»).

## Cómo se entregan los cambios

1. Rama nueva desde `origin/main` (en sesiones de Claude en la nube, la rama `claude/…` que asigne la sesión).
2. Cambio, y antes de subirlo: `npm run check` y `npm run build` sin errores.
   Si toca algo visible o las escenas 3D: capturas con Playwright y Lighthouse móvil en 100.
3. Pull request contra `main`.
4. **Claude fusiona su propio PR sin pedir permiso** cuando la comprobación «Comprobar cambios» pasa
   (autorizado por el dueño del proyecto el 2026-12-06). Fusionar con merge commit.
5. Al fusionar, `deploy.yml` publica solo («Deploy to GitHub Pages», unos 2 minutos): confirmar que terminó bien
   y avisar al usuario en español con el enlace a la página cambiada.
6. Si la comprobación falla, se arregla en la misma rama; nunca se fusiona en rojo.

Pull requests de Dependabot (uno al mes, agrupado): construir el sitio con esas versiones y comparar capturas
de las escenas 3D (portada y `/servicios/reconstruccion-3d-de-hechos/`) con `main`. Si se ven igual y la
comprobación pasa, fusionarlo. Si ya está cubierto por otro cambio, cerrarlo. Las versiones mayores se revisan a mano.

## Reglas fijas del sitio

- **Nunca** mostrar el teléfono del dueño ni correos personales en la web. Contacto por el formulario, WhatsApp y
  el correo público `info@agcriminalistica.com` (autorizado el 2026-12-18). El mensaje precargado general de WhatsApp
  es neutro; los botones de un servicio o curso pueden llevar su propio mensaje.
- El director, el magíster Alberto Gutiérrez, se nombra solo en pequeño dentro de los textos (Nosotros, cursos), sin
  destacarlo (pedido del dueño, 2026-12-18). No nombrar a la consultora asociada.
- El único lugar con datos del desarrollador es el diálogo de crédito «Codemaxon».
- Afiliados de Amazon: todos los enlaces con `tag=agcriminalist-20`; aviso exacto
  «Como afiliado de Amazon, gano con las compras que cumplen los requisitos.»; sin precios escritos a mano;
  sin enlaces de Amazon en correos ni PDF; sin copiar imágenes de Amazon.
- Nunca pedir contraseñas, códigos SMS, cédulas ni datos bancarios.
- Sin precios de los servicios (peritajes, reconstrucciones, consultoría) en la web ni en el schema (pedido del dueño,
  2026-12-18): se cotiza por WhatsApp, correo o formulario. Tampoco montos legales (SPPAT, multas) que puedan quedar viejos.
- PageSpeed móvil en 100: three.js se carga solo al interactuar o a los 5 s (`startWhenEngaged` en
  `src/lib/loadModule.ts`); sin WebGL se queda la imagen con el aviso `.nogl`.
- `/informacion-util/` va aislada: sin cabecera, pie ni menú, y sin enlaces hacia ella.
- Textos de la web en español neutro (Ecuador).

## Comprobación local

- Chromium preinstalado en la nube: `/opt/pw-browsers/chromium-1243/chrome-linux64/chrome` (pasarlo como
  `executablePath`; para WebGL: `--use-angle=swiftshader --enable-unsafe-swiftshader`).
- Lighthouse: `CHROME_PATH=<ese chromium> npx -y lighthouse@13 <url> --form-factor=mobile`.
- Figuras 3D: `scripts/figures/bake-figures.mjs` genera `public/figures/*.bin`.
