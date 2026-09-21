# 🎬 YTZero Docker - Agregador YouTube Autohospedado

[![GitHub Stars](https://img.shields.io/github/stars/pelski/ytzero?style=for-the-badge&logo=github)](https://github.com/pelski/ytzero)
[![Docker Pulls](https://img.shields.io/docker/pulls/pelski/ytzero?style=for-the-badge&logo=docker)](https://hub.docker.com/r/pelski/ytzero)
[![License](https://img.shields.io/github/license/pelski/ytzero?style=for-the-badge)](https://github.com/pelski/ytzero/blob/main/LICENSE)
[![Docker Image Version](https://img.shields.io/docker/v/pelski/ytzero?style=for-the-badge&logo=docker)](https://hub.docker.com/r/pelski/ytzero/tags)

## 📋 Descripción general

**YTZero** es un agregador de YouTube autohospedado que observa feeds públicos de canales que sigues, construye una biblioteca local con metadatos, y te proporciona una interfaz limpia sin el algoritmo de YouTube. Permite descargar videos opcionalmente vía **yt-dlp**, con sincronización de historial de visualización y reproducción entre dispositivos, todo **sin iniciar sesión ni acceder a APIs privadas**. Es la solución **privacy-first** para fans de YouTube que quieren control total sobre su experiencia de visualización.

## ✨ Características principales

- 🎯 **Feed agregado público**: Observa canales seguidos mediante feeds RSS públicos, cero login ni API privada
- 🧠 **Algoritmo propio local**: Feed limpio personalizado, sin recomendaciones de YouTube
- 📥 **Integración yt-dlp (plugin)**: Descarga automática programada + nuevos uploads, cola prioritaria, selección de calidad (1080p/720p/480p/audio-only)
- 📊 **Watch history + progress sync**: Graba visualizados, resume posición exacta, multi-dispositivo sync
- 💾 **Smart retention storage**: Cap automático en GB, elimina videos antiguos inteligentemente preservando recientes y favoritos
- 📱 **Progressive Web App (PWA)**: Instalable en home screen, funciona offline parcialmente
- 📺 **Fullscreen mobile landscape**: Auto-fullscreen en landscape (excepto iOS por limitaciones de Apple)
- 🔍 **Búsqueda temporal**: Resultados de búsqueda YouTube sin suscripción, revisar/limpiar después
- ⚙️ **Settings UI completa**: Logs en tiempo real, controles de display, gestión de almacenamiento
- 🏠 **Unraid Community App** + **Proxmox LXC installer** listos para usar
- 🐳 **Docker nativo** sencillo: `ghcr.io/pelski/ytzero:latest`
- 📜 **MIT Open Source**: Código abierto, community-driven

## 📋 Requisitos del sistema

- Docker & Docker Compose v2+
- 500 MB - 2 GB RAM mínimo (depende carga de feeds)
- 1 GB - 500+ GB espacio disco (según descargas de videos habilitadas)
- Puerto 3001 TCP (Web UI)
- Acceso a internet persistente (fetch feeds públicos de canales)
- yt-dlp binary (si descargas habilitadas, auto-instala en contenedor)
- Opcional: FFmpeg (para procesamiento de videos descargados)

> **Nota almacenamiento**: Videos descargados ocupan mucho espacio. Configura cap de retención (ej: 100GB) o descarga manual selectiva. Recomendado: SSD para cache/DB, HDD para almacén videos descargados (separar paths).

## 🐳 Instalación

### Opción 1: Docker Compose simple (recomendado, sin descargas)

```bash
mkdir -p ytzero && cd ytzero
cat > docker-compose.yml << 'EOF'
version: '3.8'
services:
  ytzero:
    image: ghcr.io/pelski/ytzero:latest
    container_name: ytzero
    restart: unless-stopped
    ports:
      - "3001:3001"
    volumes:
      # Persistencia: DB, config, cache
      - ./data:/data
    environment:
      - TZ=Europe/Madrid
      # yt-dlp plugin (descarga videos, disabled by default)
      - PLUGINS_YTDLP_ENABLED=false
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3001"]
      interval: 30s
      timeout: 5s
      retries: 3
EOF
mkdir -p data
docker compose up -d
```

### Opción 2: Con yt-dlp plugin habilitado (descarga automática)

```bash
mkdir -p ytzero && cd ytzero
cat > docker-compose.yml << 'EOF'
version: '3.8'
services:
  ytzero:
    image: ghcr.io/pelski/ytzero:latest
    container_name: ytzero
    restart: unless-stopped
    ports:
      - "3001:3001"
    volumes:
      - ./data:/data
      - ./videos:/videos  # Almacén videos descargados
    environment:
      - TZ=Europe/Madrid
      # Habilitar yt-dlp plugin
      - PLUGINS_YTDLP_ENABLED=true
      # Path descargas (obligatorio si enabled)
      - PLUGINS_YTDLP_DOWNLOADS_PATH=/videos
      # Calidad máxima (720p, 1080p, 480p, audio-only)
      - PLUGINS_YTDLP_QUALITY=720p
      # Smart retention (cap en GB, 0 = unlimited)
      - PLUGINS_YTDLP_STORAGE_CAP_GB=200
      # Auto-delete oldest si cap excedido
      - PLUGINS_YTDLP_AUTO_DELETE=true
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3001"]
      interval: 30s
      timeout: 5s
      retries: 3
EOF
mkdir -p data videos
docker compose up -d
```

### Opción 3: Con Caddy reverse proxy HTTPS

```bash
# Añadir al docker-compose.yml existente
cat >> docker-compose.yml << 'EOF'

  caddy:
    image: caddy:latest
    container_name: ytzero-caddy
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data
      - caddy_config:/config
    depends_on:
      - ytzero

volumes:
  caddy_data:
  caddy_config:
EOF

# Crear Caddyfile
cat > Caddyfile << 'EOF'
yt.tudominio.com {
  reverse_proxy ytzero:3001
}
EOF

docker compose up -d
```

### Acceder a YTZero

| Método | URL |
|--------|-----|
| Local | `http://localhost:3001` |
| Remoto HTTPS | `https://yt.tudominio.com` (si Caddy configurado) |

## ⚙️ Configuración

Variables de entorno principales (definidas en `docker-compose.yml`):

1. **TZ** - Zona horaria (ej: `Europe/Madrid`)
2. **PLUGINS_YTDLP_ENABLED** - Habilitar plugin yt-dlp (`true`/`false`, default: `false`)
3. **PLUGINS_YTDLP_DOWNLOADS_PATH** - Ruta absoluta dentro del contenedor para videos descargados (requerido si enabled)
4. **PLUGINS_YTDLP_QUALITY** - Calidad máxima: `1080p`, `720p`, `480p`, `audio-only` (default: `720p`)
5. **PLUGINS_YTDLP_STORAGE_CAP_GB** - Límite almacenamiento en GB, `0` = ilimitado (default: `0`)
6. **PLUGINS_YTDLP_AUTO_DELETE** - Eliminar automáticamente los más antiguos al exceder cap (`true`/`false`, default: `true`)

> Todas las opciones adicionales se configuran desde la **Settings UI** en la web (`http://localhost:3001/settings`).

## 🚀 Primeros pasos

1. **Acceder a la Web UI**  
   Abre `http://localhost:3001`. Interfaz aparece sin login. Sidebar: *Channels*, *Downloads*, *Settings*.

2. **Agregar canales a seguir**  
   Click `+ Add Channel` (sidebar) → Ingresa nombre o URL del canal (ej: `GENBYTE`, `Fireship`, `Mr. Beast`). YTZero busca y agrega al seguimiento. Feed observa videos nuevos automáticamente.

3. **Ver feed agregado**  
   Dashboard principal muestra todos los videos de canales seguidos recientes. Scroll para carga infinita. Click en video → reproduce directamente. Watch history se graba automático.

4. **Habilitar descargas (yt-dlp plugin)**  
   Settings → `yt-dlp Plugin` → Enable toggle → Configura: Quality, Storage Cap → Save. YTZero descarga videos automáticamente al aparecer.

5. **Gestionar descargas**  
   Tab `Downloads`: lista en progreso/completadas. Priority queue: drag-drop para reordenar. Modo "Wait for download": reproduce mientras descarga. Progress bars en thumbnails.

6. **Ver watch history + resumir**  
   Click video → inicia reproducción. Pausa en minuto 10:30. En otro dispositivo: video muestra `Resume at 10:30`. Click resume → continúa en punto exacto.

7. **Búsqueda temporal (YouTube search)**  
   Search box: `How to Docker` → Resultados YouTube (no de seguidos). Click → reproduce temporal. Settings → Review/Clear temporales después.

8. **Configurar smart retention (limpieza automática)**  
   Settings → `Storage Management` → Storage Cap: `200GB`. YTZero elimina viejos automáticamente si se excede, preserva recientes y favoritos primero.

9. **Instalar como PWA (home screen)**  
   Navegador (Chrome/Firefox): `Add to home screen` o 3-dots → `Install app`. YTZero aparece como app nativa. Funciona offline parcialmente (cached videos).

10. **Ver logs + troubleshoot**  
    ```bash
    docker logs -f ytzero
    # Settings UI también muestra logs recientes
    ```

## 💡 Casos de uso

- 🎬 **YouTube puro local**: Feed limpio, sin algoritmo de YouTube ni recomendaciones invasivas
- 📦 **Archivado de videos**: Descarga automática de canales favoritos, biblioteca local permanente
- 🔒 **Privacy-focused**: Cero login, feeds públicos, datos 100% locales en tu servidor
- 📱 **Visualización offline**: Descarga + PWA, ver sin conexión a internet
- 👨‍👩‍👧‍👦 **Familia**: Feed multi-dispositivo con historial compartido y sync de progreso
- 🏠 **DevOps homelabs**: Mismo servidor que otras apps, integración Unraid/Proxmox nativa

## 🔒 Acceso remoto seguro

La **Opción 3** con **Caddy** proporciona HTTPS automático (Let's Encrypt) y reverse proxy seguro. Para producción:

- Usa dominio propio con DNS apuntando a tu IP pública
- Caddy gestiona certificados TLS automáticamente
- Puerto 80/443 expuestos, 3001 solo interno
- Opcional: Authelia/Traefik para autenticación adicional

## 🛠️ Gestión y mantenimiento

### Ver logs en tiempo real
```bash
docker logs -f ytzero
```

### Reiniciar contenedor
```bash
docker compose restart ytzero
```

### Actualizar a versión reciente
```bash
docker pull ghcr.io/pelski/ytzero:latest
docker compose up -d
```

### Monitorear consumo de recursos
```bash
docker stats ytzero
# Típicamente: 100-300MB RAM (sin descargas)
# Picos durante yt-dlp descargas (depende calidad)
```

### Backup de datos (importante)
```bash
docker cp ytzero:/data ./backup-ytzero-$(date +%Y%m%d)
```

### Limpiar descargas antiguas (manual)
```bash
docker exec ytzero rm -rf /videos/oldest_*
# O Settings → Storage Management → Clean
```

### Resetear a defaults (si problemas)
```bash
docker compose down
rm -rf data/
docker compose up -d
```

## 📝 Licencia

**MIT License** - Código abierto, community-driven.  
Ver [LICENSE](https://github.com/pelski/ytzero/blob/main/LICENSE) en el repositorio oficial.

---

> 📖 **Guía completa en el blog**: [Cómo instalar YTZero en Docker - Agregador YouTube autohospedado sin login, descargador videos, yt-dlp](https://genbyte.blogspot.com/2026/08/como-instalar-ytzero-en-docker.html)  
> 🐙 **Repositorio oficial**: [Pelski/ytzero](https://github.com/pelski/ytzero)  
> 💬 **Community**: [GitHub Discussions](https://github.com/pelski/ytzero/discussions) | [Unraid Community App](https://github.com/pelski/ytzero/discussions/categories/unraid)