# >_ MintFetch v2

Descargador de video y audio para Android con estética de terminal de Linux. Es un proyecto personal, hecho por gusto y para aprender, con mucha ayuda de IA.

> **Estado: sin mantenimiento.** La v2.0 es la última versión y no hay más planeadas. Funciona, pero tiene fallas conocidas (están abajo).

> **El código fuente no está en este repo**, solo el APK.

## Descarga

[**MintFetch v2.0 (APK, 65 MB)**](https://github.com/semg-mc/MintFetch-v2/releases/tag/v2.0)

- Recomendado: Android 11 o superior.
- Solo celulares de 64 bits (arm64-v8a).
- No está en Play Store, así que Android te va a pedir permiso para instalarla.

Para comprobar que tu APK es el original, su SHA-256 debe ser:

```
0dc1d5a1875a77dc322cb78a093ea56f9dfa4563ee05ce4f723ea2bef96ff45d
```

## Qué hace

- **YouTube:** video en la resolución que elijas (hasta 8K si el video la tiene), audio en MP3, M4A, WAV u OPUS, y playlists.
- **Extras:** metadatos, subtítulos, miniatura en archivo aparte y SponsorBlock.
- **TikTok, Instagram, Facebook y X:** experimental. Falla seguido, y no baja publicaciones de fotos.
- **Actualizar Dependencias:** en Configuración, actualiza yt-dlp cuando los enlaces empiezan a fallar.

Los archivos quedan en `Películas/MintFetch` y `Música/MintFetch`.

## Fallas conocidas

- **No salgas de la app durante una descarga.** No trabaja en segundo plano y Android puede cortarla.
- **No gires la pantalla durante una descarga.** La app pierde el progreso en pantalla, y empezar otra descarga puede arruinar la primera.
- **Android 10 o menor:** es probable que no pueda guardar los archivos.
- **"Códec Legado"** ignora la resolución elegida y baja la más alta disponible en H.264.
- **SponsorBlock** quita más que anuncios: también intros, finales y relleno.
- No hay botón para cancelar una descarga.

## Privacidad

- Sin anuncios ni cuentas.
- El botón de reportar bugs solo abre tu app de correo con el modelo del celular y la versión de Android. Tú decides si lo envías.
- Pide acceso a internet. También declara permisos de fotos, video y audio que en realidad no usa.

## Uso responsable

Descarga solo contenido tuyo, libre o con permiso de su autor. Bajar videos puede ir contra las reglas de cada plataforma.

## Hecho con

[yt-dlp](https://github.com/yt-dlp/yt-dlp), [youtubedl-android](https://github.com/yausername/youtubedl-android), [FFmpeg](https://ffmpeg.org), [aria2](https://aria2.github.io) y Jetpack Compose.

Desarrollado por SEMG_MC. El nombre viene de Linux Mint (LMDE fue mi primer Linux) y de neofetch.
