# Emojifamilia — versión web

Aplicación web estática y responsive, diseñada en formato vertical tipo teléfono (9:16). Funciona en navegador móvil y escritorio. No necesita servidor ni base de datos: la galería se guarda en `localStorage` del navegador.

## Probar localmente

Abrí `index.html` en un navegador. Para desarrollo, también podés usar una extensión como Live Server.

## Publicar con GitHub Pages y GitHub Actions

1. Creá un repositorio en GitHub.
2. Subí el contenido de este ZIP a la raíz del repositorio (incluida la carpeta `.github`).
3. En GitHub, entrá a **Settings → Pages** y elegí **GitHub Actions** como fuente de publicación.
4. Hacé un `push` a la rama `main`. El workflow `Deploy to GitHub Pages` publicará automáticamente el sitio.

## Funciones

- Editor de emojis con caritas, ojos, bocas, accesorios y colores.
- Texto opcional sobre el sticker.
- Aleatorio, reinicio, deshacer y rehacer.
- Galería local con selección y eliminación.
- Descarga individual PNG y paquete ZIP con PNGs y `contents.json`.
- Vista de foto de referencia (no se recorta ni se incorpora automáticamente al dibujo).

## WhatsApp

El ZIP es un paquete de archivos PNG e índice, no un pack que WhatsApp importe directamente. Para instalar un pack como colección oficial se necesita una aplicación Android compatible con el formato de stickers de WhatsApp.

## Nota

La fuente Nunito/Fredoka y JSZip se cargan desde CDN; por eso requieren conexión a Internet. La galería permanece en el dispositivo/navegador donde se creó.
