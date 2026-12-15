# Pedro Quartucci · DJ

Página de una sola hoja (HTML, CSS y JS, sin dependencias) lista para GitHub Pages.

## Qué hay en la carpeta

```
index.html          la página completa
images/
  portada.jpg       fondo de la portada y foto ancha de la galería
  retrato.jpg       foto de "Sobre mí"
  foto1.jpg ... foto3.jpg   galería
  video-poster.jpg  imagen que se ve antes de que arranque el video
  og.jpg            imagen que se ve al compartir el link (1200x630)
video/
  set.mp4           video de la sección "Así se vive"
fonts/
  PedroQuartucciScript.ttf   tu tipografía manuscrita (nombre y "hablemos hoy")
```

## Cambiar textos o datos

Abrí `index.html` con cualquier editor de texto y buscá el texto que quieras cambiar
(la frase de portada, la presentación, la lista de lugares, el WhatsApp, etc.).

- WhatsApp: el número está en el formato `5492915093912` dentro de los links `wa.me`.
- Para cambiar una foto, reemplazá el archivo de `images/` conservando el mismo nombre.

## Publicar en GitHub Pages

1. En github.com: **New repository**. Nombre sugerido: `pedroquartucci` (o `tuusuario.github.io` para la URL principal).
2. **Add file → Upload files** y subí `index.html`, `README.md` y las carpetas `images` y `video` (arrastrá las carpetas enteras).
3. **Settings → Pages → Source: Deploy from a branch**, rama `main`, carpeta `/ (root)`, y guardá.
4. En 1 o 2 minutos queda online en `https://tuusuario.github.io/nombre-del-repo/`.
5. Ese link va en la bio de Instagram.

## Al compartir el link (opcional)

Para que WhatsApp e Instagram muestren la imagen `og.jpg` al compartir, en `index.html` cambiá
la línea `og:image` por la dirección completa, por ejemplo:

`<meta property="og:image" content="https://tuusuario.github.io/nombre-del-repo/images/og.jpg">`
