# Web de Lluís Mestre (v7)

Web estática (HTML + CSS + JS, sin dependencias) en catalán, español e inglés.

## Publicarla gratis (elige una)

1. **Netlify Drop** (la más rápida, 1 minuto): entra en https://app.netlify.com/drop, descomprime este zip y arrastra la carpeta. Te da una URL tipo `nombre.netlify.app` (puedes cambiar el nombre gratis en *Site settings*).
2. **GitHub Pages**: crea un repositorio público, sube todos los archivos, ve a *Settings → Pages → Deploy from a branch → main / (root)*. URL: `https://TU-USUARIO.github.io/NOMBRE-REPO/`.
3. **Cloudflare Pages**: *Workers & Pages → Create → Pages → Upload assets* y sube la carpeta.

## Después de publicar
- Añade en `<head>` de `index.html`: `<link rel="canonical" href="TU-URL">` y `<meta property="og:image" content="TU-URL/perfil.jpg">` para que se vea bien al compartir en redes.
- Dominio propio (opcional, de pago ~10 €/año): se conecta desde el panel de cualquiera de los tres servicios.
