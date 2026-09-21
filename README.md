# 🎬 YTZero Docker

[![GitHub](https://img.shields.io/badge/GitHub-Pelski%2Fytzero-181717?logo=github)](https://github.com/Pelski/ytzero)
[![Docker](https://img.shields.io/badge/Docker-ghcr.io%2Fpelski%2Fytzero-2496ED?logo=docker)](https://ghcr.io/pelski/ytzero)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 📋 Descripción general

**YTZero** es un agregador de YouTube autohospedado que observa feeds públicos de canales que sigues, construye una biblioteca local con metadatos y proporciona una interfaz limpia sin el algoritmo de YouTube. Permite descargar videos opcionalmente vía **yt-dlp**, con sincronización de historial de visualización y reproducción entre dispositivos, todo **sin iniciar sesión ni acceder a APIs privadas**. Es la solución *privacy-first* para fans de YouTube que quieren control total sobre su feed y contenido.

## ✨ Características principales

- 📺 **Agregador feed público**: Observa canales seguidos mediante feeds públicos, cero login requerido
- 🧠 **Algoritmo propio local**: Feed limpio personalizado, sin recomendaciones de YouTube
- ⬇️ **yt-dlp integración (plugin)**: Descarga automática programada + uploads recientes, cola prioritaria, selección de calidad (1080p/720p/480p/audio-only)
- 📜 **Watch history + progress**: Graba visualizados, resume posición exacta, multi-dispositivo sync
- 💾 **Smart retention storage**: Cap automático en GB, elimina videos antiguos inteligentemente preservando recientes y favoritos
- 📊 **Downloads tab + progress**: Seguimiento descargas en tiempo real, progress bars, estado de cola, drag-drop para reordenar
- 🔍 **Búsqueda temporales**: Resultados de búsqueda YouTube sin suscripción, review/clear después
- 📱 **Progressive Web App (PWA)**: Instalar en home screen, funciona offline parcialmente (cached videos)
- 📱 **Fullscreen mobile landscape**: Auto-fullscreen en landscape (excepto iOS por limitación Apple)
- ⚙️ **Settings UI**: Mostrar logs, controles display, gestión almacenamiento
- 🏠 **Unraid + Proxmox ready**: Community App listo, instalador LXC Proxmox incluido
- 🐳 **Docker nativo**: `ghcr.io/pelski/ytzero:latest`, Docker Compose simple
- 📄 **MIT open source**: Código abierto, community-driven, privacy-first approach

## 📋 Requisitos del sistema

- Docker & Docker Compose v2+
- 500 MB - 2 GB RAM mínimo (depende carga feeds)
- 1 GB - 500+ GB espacio disco (según descargas videos)
- Puerto 3001 TCP (web UI)
- Acceso internet persistente (fetch feeds públicos canales)
- yt-dlp binary (si descargas habilitadas, auto-instala)
- Opcional: FFmpeg (para processing videos descargados)

> **Nota almacenamiento**: Videos descargados ocupan mucho espacio. Configura cap retención (ej: 100GB) o descarga manual selectivo. Recomendado: SSD para cache/DB, HDD para almacén videos descargados (separar paths).

## 🐳 Instalación

### Opción 1: Docker Compose embebido simple (recomendado)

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
      TZ=Europe/Madrid
      # yt-dlp plugin (descarga videos, disabled by default)
      - PLUGINS_YTDLP_ENABLED=false
      # Si habilitas yt-dlp, configura:
      # - PLUGINS_YTDLP_DOWNLOADS_PATH=/data/videos
      # - PLUGINS_YTDLP_QUALITY=720p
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
      TZ=Europe/Madrid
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
EOF
mkdir -p data videos
docker compose up -d
```

### Opción 3: Con Caddy reverse proxy HTTPS

```bash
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

cat > Caddyfile << 'EOF'
yt.tudominio.com {
  reverse_proxy ytzero:3001
}
EOF
```

### Acceder a YTZero

- **Local**: http://localhost:3001 - Web UI local
- **Remoto HTTPS**: https://yt.tudominio.com (si Caddy configurado)

## ⚙️ Configuración

1. **Zona horaria**: Variable `TZ` (ej: `Europe/Madrid`)
2. **yt-dlp habilitado**: `PLUGINS_YTDLP_ENABLED=true`
3. **Ruta descargas**: `PLUGINS_YTDLP_DOWNLOADS_PATH=/videos` (obligatorio si enabled)
4. **Calidad video**: `PLUGINS_YTDLP_QUALITY=720p` (opciones: 1080p, 720p, 480p, audio-only)
5. **Cap almacenamiento**: `PLUGINS_YTDLP_STORAGE_CAP_GB=200` (0 = unlimited)
6. **Auto-eliminación**: `PLUGINS_YTDLP_AUTO_DELETE=true` (elimina viejos si cap excedido)
7. **Persistencia datos**: Volume `./data:/data` (DB, config, cache)
8. **Persistencia videos**: Volume `./videos:/videos` (solo si yt-dlp enabled)
9. **Healthcheck**: Verifica endpoint `/` cada 30s
10. **Reverse proxy**: Caddy para HTTPS automático (opcional)

## 🚀 Primeros pasos

1. **Acceder web UI**: Abre http://localhost:3001. Interface aparece sin login. Sidebar: Channels, Downloads, Settings
2. **Agregar canales a seguir**: Click "+ Add Channel" (sidebar). Ingresa nombre canal o URL: "GENBYTE", "Fireship", "Mr. Beast", etc. YTZero busca y agrega a seguimiento. Feed automáticamente observa videos nuevos
3. **Ver feed agregado**: Dashboard principal muestra todos videos seguidos recientes. Scroll para carga infinita. Click video reproduce directamente. Watch history se graba automático
4. **Habilitar descargas (yt-dlp plugin)**: Settings → "yt-dlp Plugin". Enable toggle. Configure: Quality (720p/1080p/480p), Storage Cap (100GB, 200GB, etc). Save. YTZero ahora descarga videos automático al aparecer
5. **Gestionar descargas**: Tab "Downloads": lista descargas en progreso/completadas. Priority queue: drag-drop para reordenar. "Wait for download" mode: reproduce mientras descarga. Progress bars en thumbnails
6. **Ver watch history + resumir**: Click video → inicia reproducción. Pausa en minuto 10:30. Otro dispositivo: video muestra "Resume at 10:30". Click resume: continúa exacto punto
7. **Búsqueda temporales (YouTube search)**: Search box: "How to Docker". Resultados YouTube (no de seguidos). Click → reproduce temporal. Settings → Review/Clear temporales después
8. **Configurar smart retention (limpieza automática)**: Settings → "Storage Management". Storage Cap: 200GB. YTZero automáticamente elimina viejos si se excede. Preserva recientes, favoritos primero
9. **Instalar como PWA (home screen)**: Navegador (Chrome/Firefox): "Add to home screen" o 3-dots → "Install app". YTZero aparece como app nativa. Funciona offline parcialmente (cached videos)
10. **Ver logs + troubleshoot**: `docker logs -f ytzero` o Settings UI muestra logs recientes

## 💡 Casos de uso

- 🎯 **YouTube puro local**: Feed limpio, sin algoritmo YouTube
- 📦 **Archivado videos**: Descarga automática canales favoritos, biblioteca local
- 🔒 **Privacy-focused**: Cero login, feeds públicos, datos propios locales
- 📱 **Offline viewing**: Descarga, PWA, ver sin internet
- 👨‍👩‍👧‍👦 **Familia**: Feed multi-dispositivo sync, historial compartido
- 🏠 **DevOps homelabs**: Mismo servidor infra que otras apps, Unraid/Proxmox integrado

## 🔒 Acceso remoto seguro

Para acceso remoto seguro se recomienda usar **Caddy reverse proxy** (Opción 3) que proporciona:
- HTTPS automático con Let's Encrypt
- Termination TLS en edge
- Configuración simple con `Caddyfile`
- Headers de seguridad por defecto

Alternativas: Traefik, Nginx Proxy Manager, Cloudflare Tunnel.

## 🛠️ Gestión y mantenimiento

### Ver logs en tiempo real
```bash
docker logs -f ytzero
```

### Restart container
```bash
docker compose restart ytzero
```

### Actualizar a versión reciente
```bash
docker pull ghcr.io/pelski/ytzero:latest
docker compose up -d
```

### Monitorear consumo
```bash
docker stats ytzero
# Típicamente: 100-300MB RAM (sin descargas)
# Picos durante yt-dlp descargas (depende calidad)
```

### Backup datos (importante)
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

MIT License - Código abierto, community-driven. Ver [LICENSE](https://github.com/Pelski/ytzero/blob/main/LICENSE) en repositorio oficial.

---

> 📖 **Basado en el post**: [Cómo instalar YTZero en Docker - Agregador YouTube autohospedado sin login, descargador videos, yt-dlp](https://genbyte.blogspot.com/2026/08/como-instalar-ytzero-en-docker.html)