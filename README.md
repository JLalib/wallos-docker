# 📊 Wallos: Rastreador de Suscripciones Personal Autohospedado

[![GitHub Stars](https://img.shields.io/github/stars/ellite/Wallos?style=for-the-badge&logo=github)](https://github.com/ellite/Wallos)
[![Docker Pulls](https://img.shields.io/docker/pulls/bellamy/wallos?style=for-the-badge&logo=docker)](https://hub.docker.com/r/bellamy/wallos)
[![License](https://img.shields.io/github/license/ellite/Wallos?style=for-the-badge)](https://github.com/ellite/Wallos/blob/main/LICENSE.md)
[![Demo](https://img.shields.io/badge/Demo-Online-brightgreen?style=for-the-badge)](https://demo.wallosapp.com)

---

## 📋 Descripción general

**Wallos** es una aplicación web potente, de código abierto y autohospedada diseñada para permitirte gestionar tus finanzas con facilidad. Olvídate de hojas de cálculo complicadas y software financiero costoso: Wallos simplifica el proceso de seguimiento de gastos y te ayuda a obtener un mejor control sobre tu vida financiera. Al ser autohospedada, garantiza que tus datos financieros permanezcan privados y seguros en tu propio servidor.

Combina gestión de suscripciones, soporte multi-moneda con conversión automática vía API Fixer, notificaciones multicanal, autenticación OIDC/OAuth, recomendaciones con IA (ChatGPT, Gemini, Ollama local) y una interfaz responsive con modo oscuro, todo en un contenedor Docker listo para producción.

---

## ✨ Características principales

- **Gestión de Suscripciones** – Mantén el control de tus suscripciones y pagos recurrentes, asegurándote de no perder ninguna fecha de vencimiento
- **Gestión de Categorías** – Organiza tus gastos en categorías personalizables para obtener información sobre tus hábitos de gasto
- **Soporte Multi-moneda** – Admite múltiples monedas, permitiéndote gestionar tus finanzas en la moneda de tu elección
- **Conversión de Moneda** – Integración con la API de Fixer para obtener tipos de cambio y ver todas tus suscripciones en tu moneda principal
- **Privacidad de Datos** – Al ser una aplicación autohospedada, garantiza que tus datos financieros permanezcan privados y seguros en tu propio servidor
- **Personalización** – Adapta Wallos a tus necesidades con categorías, monedas, temas y otras opciones de visualización personalizables
- **Opciones de Ordenación** – Permite ver tus suscripciones desde diferentes perspectivas
- **Búsqueda de Logotipos** – Busca en la web el logotipo de tus suscripciones si no los tienes disponibles para subir
- **Vista Móvil** – Diseño responsive para usar Wallos sobre la marcha
- **Estadísticas** – Gráficos y resúmenes para otra perspectiva sobre tus gastos
- **Notificaciones Multicanal** – Email, Discord, Pushover, Telegram, Gotify y webhooks para avisos de próximos pagos
- **Soporte Multi-idioma** – Interfaz disponible en varios idiomas con sistema de traducciones colaborativo
- **OIDC con OAuth** – Autenticación mediante proveedores OIDC/OAuth, configurable por variables de entorno o interfaz de administración
- **Recomendaciones con IA** – Integración con ChatGPT, Gemini u Ollama local para generar recomendaciones de optimización de suscripciones

---

## 📋 Requisitos del sistema

- **Docker Engine** (recomendado 25+ para healthcheck con `--start-interval`)
- Para instalación baremetal:
  - NGINX o Apache
  - PHP 8.3 con módulos: `curl`, `dom`, `gd`, `intl`, `openssl`, `sqlite3`, `zip`, `mbstring`, `fpm`
  - SQLite (incluido en la imagen Docker)
  - Cron (dcron incluido en la imagen Docker para tareas programadas)

---

## 🐳 Instalación

### Docker Compose (Recomendado)

Despliegue estándar con volúmenes persistentes para base de datos y logotipos. Ajusta la zona horaria (`TZ`) según tu ubicación.

```yaml
services:
  wallos:
    container_name: wallos
    image: bellamy/wallos:latest
    ports:
      - "8282:80/tcp"
    environment:
      TZ: America/Toronto
    volumes:
      - ./db:/var/www/html/db
      - ./logos:/var/www/html/images/uploads/logos
    restart: unless-stopped
```

### Docker Compose sin Healthcheck

Versión para Docker Engine anterior a 25 o para arranque más rápido desactivando el healthcheck.

```yaml
services:
  wallos:
    container_name: wallos
    image: bellamy/wallos:latest
    ports:
      - "8282:80/tcp"
    environment:
      TZ: America/Toronto
    volumes:
      - ./db:/var/www/html/db
      - ./logos:/var/www/html/images/uploads/logos
    restart: unless-stopped
    healthcheck:
      test: ["NONE"]
```

### Docker Run

Comando equivalente a `docker run` para despliegue rápido sin compose. Reemplaza las rutas de volúmenes según tu sistema.

```bash
docker run -d \
  --name wallos \
  -v /path/to/config/wallos/db:/var/www/html/db \
  -v /path/to/config/wallos/logos:/var/www/html/images/uploads/logos \
  -e TZ=Europe/Berlin \
  -p 8282:80 \
  --restart unless-stopped \
  bellamy/wallos:latest
```

### Docker Run sin Healthcheck

Variante desactivando el healthcheck para compatibilidad con Docker 25.

```bash
docker run -d \
  --name wallos \
  -v /path/to/config/wallos/db:/var/www/html/db \
  -v /path/to/config/wallos/logos:/var/www/html/images/uploads/logos \
  -e TZ=Europe/Berlin \
  -p 8282:80 \
  --restart unless-stopped \
  --health-cmd=NONE \
  bellamy/wallos:latest
```

---

## ⚙️ Configuración

1. **Acceso Web** – Abre el navegador en `http://IP_DEL_HOST:8282` (o el puerto configurado). En la primera ejecución se requiere crear una cuenta de usuario
2. **Demo Oficial** – Disponible en https://demo.wallosapp.com (base de datos reiniciada cada 2 horas). Credenciales: usuario `demo`, contraseña `demo`
3. **Configuración Inicial** – Tras el primer acceso, ve a **Ajustes** para personalizar avatar, añadir miembros del hogar, gestionar categorías y monedas
4. **API Key Fixer** – Obtén una API Key gratuita en [Fixer](https://fixer.io/#pricing_plan) y añádela en los ajustes para activar la conversión de moneda
5. **OIDC/OAuth (Opcional)** – Configura autenticación federada mediante variables de entorno (ver sección *Configuración avanzada*)
6. **IA (Opcional)** – Configura proveedor de IA en **Ajustes IA**: OpenAI (ChatGPT), Google Gemini u Ollama local
6. **SSRF Allowlist (Opcional)** – Define `SSRF_ALLOWLIST` para permitir conexiones a endpoints privados (webhooks, SMTP, OIDC)

---

## 🚀 Primeros pasos

1. Clona este repositorio o crea un directorio para tu despliegue:
   ```bash
   mkdir wallos && cd wallos
   ```
2. Crea el archivo `docker-compose.yml` con el contenido de la sección **Instalación**
3. Ajusta la variable `TZ` a tu zona horaria (ej. `Europe/Madrid`, `America/Mexico_City`)
4. Levanta el contenedor:
   ```bash
   docker compose up -d
   ```
5. Accede a `http://localhost:8282` y crea tu cuenta de administrador
6. Ve a **Ajustes** → **General** para configurar moneda principal, zona horaria y preferencias
7. (Opcional) Añade tu **API Key de Fixer** en **Ajustes** → **Monedas** para conversión automática
8. (Opcional) Configura **notificaciones** en **Ajustes** → **Notificaciones** (Discord, Telegram, Email, etc.)
9. (Opcional) Habilita **OIDC/OAuth** mediante variables de entorno o UI de administración
10. ¡Empieza a añadir tus suscripciones!

---

## 💡 Casos de uso

- Control de suscripciones personales y familiares (streaming, software, gimnasio, etc.)
- Seguimiento de gastos recurrentes en múltiples monedas con conversión automática
- Presupuesto doméstico con categorización y estadísticas visuales
- Notificaciones automáticas de pagos próximos por email, Discord, Telegram, Gotify, Pushover o webhooks
- Autenticación centralizada mediante proveedores OIDC/OAuth (Keycloak, Authentik, Google, Microsoft, etc.)
- Análisis de optimización de suscripciones con recomendaciones generadas por IA (OpenAI, Gemini, Ollama local)
- Auditoría de gastos anuales con tareas programadas de almacenamiento de costes totales

---

## 🔒 Acceso remoto seguro

Para exponer Wallos de forma segura a Internet, se recomienda:

- **Reverse Proxy** (Nginx Proxy Manager, Traefik, Caddy) con terminación TLS
- **Autenticación adicional** mediante Authelia, Authentik o Cloudflare Access
- **Red privada** (Tailscale, WireGuard, ZeroTier) sin exponer puertos públicos
- **Configurar `OIDC_REDIRECT_URL`** con tu dominio público HTTPS
- **Definir `SSRF_ALLOWLIST`** para permitir callbacks OIDC y webhooks internos

---

## 🛠️ Gestión y mantenimiento

### Actualización de Imagen Docker

Descarga la nueva imagen y recrea el contenedor manteniendo los volúmenes. Los datos persisten en `./db` y `./logos`.

```bash
docker pull bellamy/wallos:latest
cd /ruta/a/docker-compose
docker compose up -d --force-recreate
```

### Actualización Baremetal

Vuelve a descargar el repositorio o ejecuta `git pull`. Verifica requisitos PHP. Ejecuta migraciones accediendo a `/endpoints/db/migrate.php` o por CLI:

```bash
cd /var/www/html
git pull
php endpoints/db/migrate.php
```

### Copias de Seguridad

Respalda el directorio `./db` (contiene `wallos.db` SQLite) y `./logos`. Para backup en caliente de SQLite, usa la herramienta `sqlite3` con `.backup` o copia el archivo tras detener el contenedor.

```bash
# Backup en frío (contenedor detenido)
docker stop wallos
cp -r ./db ./db_backup_$(date +%F)
cp -r ./logos ./logos_backup_$(date +%F)
docker start wallos
```

### Healthcheck y Logs

- Healthcheck integrado en `/health.php` (intervalo 2m, timeout 2s)
- Logs de PHP-FPM y Nginx en stdout/stderr del contenedor
- Logs de cron en `/var/log/cron/` dentro del contenedor

```bash
# Logs principales
docker logs wallos --tail 100 -f

# Logs de cron
docker exec wallos ls -la /var/log/cron/
docker exec wallos tail -f /var/log/cron/updatenextpayment.log
```

### Migración de Base de Datos

Las migraciones se ejecutan automáticamente al registrar el primer usuario o al acceder a `/endpoints/db/migrate.php`. En actualizaciones, ejecuta la migración manualmente si no se lanza automáticamente.

```bash
docker exec wallos php /var/www/html/endpoints/db/migrate.php
```

---

## 📝 Licencia

Este proyecto está licenciado bajo **GPL-3.0** – consulta el archivo [LICENSE.md](https://github.com/ellite/Wallos/blob/main/LICENSE.md) para más detalles.

---

> 📖 **Artículo original**: [Wallos: Rastreador de Suscripciones Personal Autohospedado](https://genbyte.blogspot.com/2026/11/wallos-rastreador-de-suscripciones.html)  
> 🎥 **Vídeo tutorial**: [Canal GENBYTE en YouTube](https://www.youtube.com/@GENBYTE)  
> 🐳 **Imagen Docker**: [bellamy/wallos en Docker Hub](https://hub.docker.com/r/bellamy/wallos)  
> ⭐ **Repositorio oficial**: [ellite/Wallos en GitHub](https://github.com/ellite/Wallos)