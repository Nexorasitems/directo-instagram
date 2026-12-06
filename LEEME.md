# directo: automatizaciones de Instagram (versión de Nexorasitems)

Esta es una copia de [directo](https://github.com/RafaTatay/directo) de Rafa Tatay (licencia MIT) con dos cambios:

- **El mensaje se repite siempre.** Si alguien comenta la palabra clave otra vez, vuelve a recibir el DM. Solo se ignora si lo hace dos veces en menos de un minuto.
- **Funciona en Windows.** `scripts/dt.mjs` ya no falla con rutas que llevan espacios ni con `npx`.

## Cómo usarlo

1. Instala [Node.js](https://nodejs.org) (versión 20 o superior) y crea una cuenta gratis en [Cloudflare](https://dash.cloudflare.com).
2. Descarga este repositorio con el botón verde **Code → Download ZIP** y descomprímelo. También puedes usar `git clone`.
3. Abre la carpeta con [Claude Code](https://claude.com/claude-code) y dile: *"instala directo para mi Instagram @tucuenta"*. Te guiará paso a paso, siguiendo `SETUP.md`.
4. Necesitas una cuenta de Instagram **profesional** (empresa o creador) vinculada a una página de Facebook. También tienes que crear tu propia app en Meta; la guía te explica cómo.

Cada persona usa **sus propias** claves y su propia cuenta de Cloudflare. No hay contraseñas en este repositorio: `.env`, `directo.config.json` y `MY-SETUP.md` se crean en tu ordenador y nunca se suben.

Consejos:

- Con tráfico real, activa **Workers Paid** en Cloudflare (5 $/mes). Con el plan gratis, algunas tareas se paran sin avisar.
- Con el acceso estándar de Meta solo llegan los **comentarios**: los toques en botones y los DMs no le llegan a la app. Usa mensajes con botones que abran un enlace, que es como está montada la automatización de bienvenida.
