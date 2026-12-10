# Voz Noticia 0.1
PWA experimental de transcripción y apoyo periodístico local. Sin claves API ni servidor propio.

## Publicar
Crea un repositorio público en GitHub, sube todos los archivos de esta carpeta directamente a la raíz (no el ZIP), confirma el commit y entra a Settings > Pages > Deploy from a branch > main > /(root) > Save. Abre la URL HTTPS que aparece en Pages. Para desarrollo local usa `python -m http.server 8000` y abre http://localhost:8000.

## Primer uso
Usa Chrome o Edge actualizado, selecciona Tiny y CPU, y prueba un WAV o MP3 corto. La primera descarga requiere internet. El modelo se descarga de Hugging Face y las bibliotecas de jsDelivr. El audio se decodifica y procesa en el dispositivo. El modelo Qwen experimental requiere WebGPU y descarga adicional. Los modelos y librerías tienen sus propias licencias.

## Estado
Código inicial, sintaxis JavaScript comprobada; no se ha ejecutado inferencia real ni probado en dispositivos. Los videos dependen de los códecs que AudioContext pueda decodificar; convierte a WAV si falla. No incluye FFmpeg, diarización automática, Silero VAD, transcripción en vivo, ni exportación DOCX nativa. El botón Word genera HTML compatible con Word en archivo .doc; PDF utiliza impresión. El historial local guarda texto y segmentos, no audio. El modo sin conexión es experimental: la aplicación y algunos recursos se almacenan en caché y los modelos usan caché propia, pero no se garantiza disponibilidad offline completa. No publiques citas sin comprobarlas con el audio. El resumen extractivo no es un análisis factual. El asistente Qwen puede inventar información. Evita grabaciones extensas en equipos con poca memoria. El almacenamiento puede ser eliminado por el navegador.
