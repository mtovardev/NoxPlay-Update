# NoxPlay Update Channel (Public)

Canal público de actualizaciones automáticas OTA para **NoxPlay Android** (Old Studio).

## Cómo publicar una nueva versión en vivo
1. Compila tu APK release firmado (`flutter build apk --release`).
2. En este repositorio ve a **Releases → Draft a new release**, crea un tag (ej. `v3.3.1`), sube `app-release.apk` y publica el Release.
3. Edita `version.json` en la rama `main` con:
   - `versionName`: nueva versión (ej. `"3.3.1"`)
   - `versionCode`: número superior al anterior (ej. `15`)
   - `apkUrl`: enlace directo al `.apk` publicado en GitHub Releases
   - `sha256`: hash SHA-256 del `.apk` (`Get-FileHash -Algorithm SHA256` o déjalo vacío si no deseas comprobarlo)
4. Opcionalmente en **NoxPlay → Consola Admin → Push & OTA**, toca **Enviar PUSH global** (plantilla `Nueva actualización`) para notificar al instante a todos los usuarios.
