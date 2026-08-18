# 🎬 YTZero Docker

[![GitHub](https://img.shields.io/badge/GitHub-Pelski%2Fytzero-181717?logo=github)](https://github.com/Pelski/ytzero)
[![Docker](https://img.shields.io/badge/Docker-ghcr.io%2Fpelski%2Fytzero-2496ED?logo=docker)](https://github.com/Pelski/ytzero/pkgs/container/ytzero)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](https://github.com/Pelski/ytzero/blob/main/LICENSE)

## 📋 Descripción general

**YTZero** es un agregador de YouTube autohospedado que observa feeds públicos de canales que sigues, construye una biblioteca local con metadatos y te proporciona una interfaz limpia sin el algoritmo de YouTube. Permite descargar videos opcionalmente vía **yt-dlp**, con sincronización de historial de visualización y reproducción entre dispositivos, todo **sin iniciar sesión ni acceder a APIs privadas**. Es la solución *privacy-first* para fans de YouTube.

> 📖 Basado en el artículo: [Cómo instalar YTZero en Docker - Agregador YouTube autohospedado sin login, descargador videos, yt-dlp](https://genbyte.blogspot.com/2026/08/como-instalar-ytzero-en-docker.html)

## ✨ Características principales

- 🎯 **Feed agregado**: Todos los videos de canales seguidos, nada más
- 📦 **Metadata fetching**: Títulos, descripciones, thumbnails, duraciones
- ⬇️ **yt-dlp integration** (plugin): Descarga automática programada + uploads frescos
- 📋 **Priority queue**: Modo "wait for download" con reordenamiento drag & drop
- 🎬 **Quality selection**: 1080p / 720p / 480p / audio-only
- 🧠 **Smart retention**: Cap de almacenamiento automático, elimina viejos inteligentemente
- 📊 **Downloads tab**: Seguimiento de descargas, progress bars en tiempo real, estado de cola
- 📜 **Watch history + progress**: Graba visualizados + resume position exacta
- 🔄 **Multi-device sync**: Sincroniza historial de visualización entre dispositivos
- 🔍 **Búsqueda temporales**: Resultados de búsqueda YouTube sin suscripción (review/clear después)
- 📱 **Progressive Web App (PWA)**: Instalar en home screen, funciona offline parcialmente
- 📺 **Fullscreen mobile landscape**: Auto-fullscreen en landscape (excepto iOS por limitación de Apple)
- ⚙️ **Settings UI**: Mostrar logs, controles de display, gestión de almacenamiento
- 🖥️ **Unraid ready**: Community App listo
- 🐧 **Proxmox LXC**: Instalador incluido
- 🐳 **Docker nativo**: `ghcr.io/pelski/ytzero:latest`
- 📄 **MIT open source**: Código abierto, community-driven

## 📋 Requisitos del sistema

- Docker & Docker Compose v2+
- 500 MB - 2 GB RAM mínimo (depende carga de feeds)
- 1 GB - 500+ GB espacio disco (según descargas de videos)
- Puerto 3001 TCP (web UI)
- Acceso a internet persistente (fetch feeds públicos de canales)
- yt-dlp binary (si descargas habilitadas, auto-instala)
- **Opcional**: FFmpeg (para processing de videos descargados)

> ⚠️ **Nota almacenamiento**: Videos descargados ocupan mucho espacio. Configura cap de retención (ej: 100GB) o descarga manual selectivo. Recomendado: SSD para cache/DB, HDD para almacén videos descargados (separar paths).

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
      - TZ=Europe/Madrid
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

| Método | URL |
|--------|-----|
| Local | `http://localhost:3001` |
| HTTPS remoto (con Caddy) | `https://yt.tudominio.com` |

## ⚙️ Configuración

Variables de entorno principales:

1. **`TZ`** — Zona horaria (ej: `Europe/Madrid`)
2. **`PLUGINS_YTDLP_ENABLED`** — Habilitar plugin yt-dlp (`true`/`false`, default: `false`)
3. **`PLUGINS_YTDLP_DOWNLOADS_PATH`** — Ruta obligatoria si enabled (ej: `/videos`)
4. **`PLUGINS_YTDLP_QUALITY`** — Calidad: `1080p`, `720p`, `480p`, `audio-only` (default: `720p`)
5. **`PLUGINS_YTDLP_STORAGE_CAP_GB`** — Cap almacenamiento en GB, `0` = unlimited (default: `0`)
6. **`PLUGINS_YTDLP_AUTO_DELETE`** — Auto-eliminar más antiguos al exceder cap (`true`/`false`, default: `true`)

## 🚀 Primeros pasos

1. **Acceder web UI**  
   Abre `http://localhost:3001` — Interface aparece: no login needed. Sidebar: *Channels, Downloads, Settings*

2. **Agregar canales a seguir**  
   Click `+ Add Channel` (sidebar) → Ingresa nombre canal o URL:  
   Ej: `"GENBYTE"`, `"Fireship"`, `"Mr. Beast"`, etc.  
   YTZero busca, agrega a seguimiento. Feed automáticamente observa videos nuevos.

3. **Ver feed agregado**  
   Dashboard principal: todos videos seguidos recientes.  
   Scroll: carga más videos (infinite scroll).  
   Click video: reproduce directamente. Watch history se graba automático.

4. **Habilitar descargas (yt-dlp plugin)**  
   Settings → `yt-dlp Plugin` → Enable toggle → Configure: Quality, Storage Cap → Save.  
   YTZero ahora descarga videos automático al aparecer.

5. **Gestionar descargas**  
   Tab `Downloads`: lista descargas en progreso/completadas.  
   Priority queue: drag & drop para reordenar.  
   `Wait for download` mode: reproduce mientras descarga.  
   Progress bars en thumbnails.

6. **Ver watch history + resumir**  
   Click video → inicia reproducción.  
   Pausa en minuto 10:30 → Otro dispositivo: video muestra `Resume at 10:30`.  
   Click resume → continúa exacto punto.

7. **Búsqueda temporales (YouTube search)**  
   Search box: `"How to Docker"` → Resultados YouTube (no de seguidos).  
   Click → reproduce temporal.  
   Settings → Review/Clear temporales después.

8. **Configurar smart retention (limpieza automática)**  
   Settings → `Storage Management` → Storage Cap: `200GB`.  
   YTZero automáticamente elimina viejos si se excede. Preserva recientes, favoritos primero.

9. **Instalar como PWA (home screen)**  
   Navegador (Chrome/Firefox): `Add to home screen` o 3-dots → `Install app`.  
   YTZero aparece como app nativa. Funciona offline parcialmente (cached videos).

10. **Ver logs + troubleshoot**  
    ```bash
    docker logs -f ytzero
    # Settings UI también muestra logs recientes
    ```

## 💡 Casos de uso

- 🎬 **YouTube puro local**: Feed limpio, sin algoritmo YouTube
- 📦 **Archivado videos**: Descarga automática canales favoritos → Biblioteca local
- 🔒 **Privacy-focused**: Cero login. Feeds públicos. Datos propios locales
- 📱 **Offline viewing**: Descarga, PWA, ver sin internet
- 👨‍👩‍👧‍👦 **Familia**: Feed multi-dispositivo sync. Historial compartido
- 🏠 **DevOps homelabs**: Mismo servidor infra que otras apps. Unraid/Proxmox integrado

## 🔒 Acceso remoto seguro

Usa **Caddy** (Opción 3) para HTTPS automático con Let's Encrypt:

```bash
# Ya incluido en Opción 3: Caddyfile + docker-compose
# Caddy obtiene certificado automáticamente al acceder a yt.tudominio.com
```

Alternativas: Traefik, Nginx Proxy Manager, Cloudflare Tunnel.

## 🛠️ Gestión y mantenimiento

```bash
# Ver logs en tiempo real
docker logs -f ytzero

# Restart container
docker compose restart ytzero

# Actualizar a versión reciente
docker pull ghcr.io/pelski/ytzero:latest
docker compose up -d

# Monitorear consumo
docker stats ytzero
# Típicamente: 100-300MB RAM (sin descargas)
# Picos durante yt-dlp descargas (depende calidad)

# Backup datos (importante)
docker cp ytzero:/data ./backup-ytzero-$(date +%Y%m%d)

# Limpiar descargas antiguas (manual)
docker exec ytzero rm -rf /videos/oldest_*
# O Settings → Storage Management → Clean

# Resetear a defaults (si problemas)
docker compose down
rm -rf data/
docker compose up -d
```

## 📝 Licencia

MIT License — Código abierto, community-driven.  
Ver [LICENSE](https://github.com/Pelski/ytzero/blob/main/LICENSE) en el repositorio oficial.

---

> 📖 **Artículo original**: [Cómo instalar YTZero en Docker - Agregador YouTube autohospedado sin login, descargador videos, yt-dlp](https://genbyte.blogspot.com/2026/08/como-instalar-ytzero-en-docker.html)  
> 🐙 **Repo oficial**: [Pelski/ytzero](https://github.com/Pelski/ytzero)  
> 📦 **Docker Hub**: [ghcr.io/pelski/ytzero](https://github.com/Pelski/ytzero/pkgs/container/ytzero)