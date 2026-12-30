# Transcriptor de letras 2.0

Subí un audio en formato .mp3 y la app transcribe la letra usando el modelo Whisper (base), que corre en el navegador o en la app de Android.

## Uso

1. Elegí un audio o video (MP3, MP4, M4A o WAV).
2. Tocá **Transcribir**. La primera vez descarga el modelo de voz.
3. Revisá y corregí la letra en el cuadro de texto.
4. Copiala o bajala como .txt. Reiniciar limpia todo para empezar otra.

## App para Android (APK)

Cada push a `main` ejecuta el workflow **Build APK** en GitHub Actions. Al terminar, el APK queda en la pestaña Actions, en la sección Artifacts, con el nombre `transcriptor-letras-apk`.
