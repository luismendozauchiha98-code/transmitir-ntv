# Plataforma de streaming — MVP

Panel administrativo Node.js + PostgreSQL en Render y servidor multimedia MediaMTX en un VPS independiente.

## Incluye
- Alta/baja de canales con claves de publicación generadas aleatoriamente.
- Autorización HTTP de publicación en MediaMTX.
- Entrada RTMP y SRT (SRT usa stream IDs; revisar el formato de publicación indicado por la versión de MediaMTX).
- Salida HLS/M3U8 y reproductor HTML.
- Conteo de sesiones del reproductor y espectadores únicos aproximados mediante heartbeat.
- No recodifica: la señal se distribuye en su formato de entrada compatible.

## Arquitectura
- Render: API, panel y PostgreSQL.
- VPS: MediaMTX; puertos públicos TCP 1935 (RTMP), TCP 8888 (HLS) y UDP 8890 (SRT).
- HTTPS recomendado para HLS mediante Nginx/Caddy delante de MediaMTX.
- No alojar MediaMTX en Render: este MVP requiere puertos TCP/UDP dedicados.

## 1. Publicar el panel en Render
1. Sube este repositorio a GitHub.
2. En Render elige **New > Blueprint** y selecciona el repositorio.
3. Render leerá `render.yaml` y creará el servicio y PostgreSQL.
4. Completa `ADMIN_EMAIL`, `ADMIN_PASSWORD`, `PUBLIC_BASE_URL`, `MEDIA_MTX_API_URL`, `MEDIA_MTX_API_USER`, `MEDIA_MTX_API_PASS`, `MEDIA_MTX_PUBLISH_USER`, `MEDIA_MTX_PUBLISH_PASS`, `MEDIA_MTX_HLS_BASE`, `MEDIA_MTX_SRT_HOST` y `APP_ORIGIN`.
5. Configura `JWT_SECRET` (Render lo genera automáticamente).

## 2. Preparar el VPS multimedia
Requisitos iniciales sugeridos: Ubuntu 24.04, 2 vCPU, 2–4 GB RAM. El ancho de banda de salida es el factor principal al aumentar espectadores.
1. Instala Docker y Docker Compose.
2. Clona el repositorio en el VPS.
3. Edita `mediamtx/mediamtx.yml`: reemplaza la URL de autorización por la URL real del panel.
4. Para producción, configura API y métricas solo en localhost (ya están así) y usa un proxy HTTPS para HLS.
5. Ejecuta `docker compose up -d`.
6. Abre en el firewall TCP 1935 y UDP 8890 para entrada; TCP 8888 solo si decides exponer HLS directamente. Es preferible publicar HLS por HTTPS con Caddy/Nginx.

## 3. Variables del servicio Render
- `ADMIN_EMAIL`: correo administrador.
- `ADMIN_PASSWORD`: contraseña inicial fuerte.
- `PUBLIC_BASE_URL`: URL pública del panel.
- `APP_ORIGIN`: origen web permitido si luego agregas CORS.
- `MEDIA_MTX_API_URL`: URL privada/protegida de la API de MediaMTX (reservada para métricas avanzadas).
- `MEDIA_MTX_API_USER`, `MEDIA_MTX_API_PASS`: credenciales API si se habilita autenticación en proxy.
- `MEDIA_MTX_PUBLISH_USER`, `MEDIA_MTX_PUBLISH_PASS`: usuario/contraseña de publicación global si tu cliente requiere campos separados. Las claves de canal se validan por `/api/mtx-auth`.
- `MEDIA_MTX_HLS_BASE`: URL pública base HLS, por ejemplo `https://stream.midominio.com`.
- `MEDIA_MTX_SRT_HOST`: host público del VPS.
- `MEDIA_MTX_RTMP_HOST`: host público del VPS para mostrar la URL de entrada RTMP.
- `MEDIA_MTX_SRT_PORT`: 8890.

## 4. Configuración de OBS/vMix
- RTMP: servidor `rtmp://HOST-VPS:1935/SLUG`; clave de transmisión: clave generada en el panel.
- SRT: configurar el emisor en modo caller hacia `srt://HOST-VPS:8890` con stream ID de publicación según MediaMTX, por ejemplo `publish:SLUG`; la autenticación SRT por passphrase debe configurarse de acuerdo con el modo de autenticación que se implemente. La autorización HTTP del MVP debe probarse con la versión concreta de MediaMTX y el cliente.
- HLS: `https://stream.midominio.com/SLUG/index.m3u8`.
- Player: `https://PANEL.onrender.com/player/SLUG`.

## 5. Contador de espectadores: alcance real
El contador HTML registra:
- Sesiones activas: pestañas/reproductores que envían heartbeat.
- Espectadores únicos estimados: identificadores aleatorios persistidos en localStorage.
No identifica personas reales. Borrar datos del navegador, usar incógnito o cambiar de dispositivo genera otro identificador. Compartir el mismo navegador entre personas puede fusionarlas. No contar accesos directos a M3U8 o clientes SRT como espectadores web. Para SRT/RTMP de salida, consultar las conexiones del servidor MediaMTX y agregarlas en una siguiente iteración.

## 6. Limitaciones importantes de esta primera versión
- El panel no realiza transcodificación ni ABR; conserva el formato de entrada.
- La creación de claves RTMP funciona con el endpoint HTTP de autorización y debe probarse en el VPS con la versión de MediaMTX elegida.
- El conteo web depende del reproductor HTML; los reproductores externos que consuman el M3U8 directamente no envían heartbeat.
- La salida SRT y el conteo de lectores SRT requieren validar el stream ID y el API de conexiones de MediaMTX con la versión fijada.
- No se ha incluido todavía gestión de roles, cuotas, facturación, DRM, grabación ni protección anti-hotlink.
- Antes de producción, añade HTTPS, límites de bitrate, firewall, backups y pruebas de carga.

## Desarrollo local
```bash
npm install
# Configura DATABASE_URL, JWT_SECRET, ADMIN_EMAIL y ADMIN_PASSWORD
npm start
```

## Seguridad
No publiques claves ni `.env` en GitHub. Usa secretos de Render. Restringe el endpoint `/api/mtx-auth` al servidor multimedia mediante firewall/proxy cuando sea posible. La primera versión permite lectura HLS pública para canales habilitados; añade tokens de reproducción antes de distribuir contenido privado.
