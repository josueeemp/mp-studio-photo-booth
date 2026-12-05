MP STUDIO PHOTO BOOTH - prototipo beta

Archivos:
- index.html: aplicación
- manifest.webmanifest: metadatos para instalar como PWA
- sw.js: caché básica

Para probar en iPhone:
1. Publica estos archivos en un hosting HTTPS (por ejemplo GitHub Pages).
2. Abre la URL en Safari en el iPhone.
3. Permite el acceso a la cámara.
4. Pulsa Activar cámara y después Iniciar 4 fotos.
5. Carga el logotipo PNG.
6. Pulsa Crear postal.
7. Pulsa Preparar impresión y usa Compartir > Imprimir > Canon SELPHY CP1500.

Notas:
- La cámara requiere HTTPS y permiso del usuario.
- iOS controla el diálogo AirPrint; la app no puede forzar una impresión silenciosa.
- La composición se genera a 1181 x 1748 px para una postal vertical aproximada de 10 x 15 cm.
- Antes de usar en eventos, hacer pruebas de color, recorte y márgenes con el papel exacto.
- Esta versión beta no incluye sincronización ni almacenamiento de sesiones.

Logotipo:
- logo.png contiene el logotipo que proporcionaste, recortado conservando transparencia.
- Se carga automáticamente en el área inferior del collage. El selector de logotipo permite reemplazarlo si lo deseas.
