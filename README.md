# Unbroker Board · escritorio

Instaladores de la app de escritorio de Board. Aquí no hay código fuente.

## Descargar

Entra a [Releases](https://github.com/unbroker-app/board-releases/releases) y abre la versión más reciente (`vX.Y.Z` o `vX.Y.Z-beta.N`):

- **macOS**: `Board_<versión>_x64.dmg` (Intel) o `Board_<versión>_aarch64.dmg` (Apple Silicon). Abre el DMG y arrastra Board a Aplicaciones.
- **Windows**: `Board_<versión>_x64-setup.exe`.

Después de instalarla, **la app se actualiza sola**: cuando hay una versión nueva la descarga, verifica su firma y te muestra "Hay una versión nueva de Board → Reiniciar y actualizar".

## Canales

- `beta`: builds de desarrollo, para el equipo. Las versiones beta buscan actualizaciones cada 20 minutos.
- `stable`: versiones estables. Buscan actualizaciones cada 6 horas.

Los releases llamados `beta` y `stable` solo guardan el manifiesto (`latest.json`) que lee la app. No descargues nada desde ahí.

FFmpeg va incluido bajo LGPL 2.1 (ver `FFMPEG-LICENSE.txt` dentro de la app).
