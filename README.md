# n8n con Docker Compose

Este repositorio entrega una configuración mínima para ejecutar una instancia de [n8n](https://n8n.io) usando Docker Compose. El contenedor expone la aplicación en el puerto `5678` y persiste los datos en la carpeta `n8n_data`.

## Requisitos previos
- Docker Engine 20.10+ y Docker Compose v2 (incluido en Docker Desktop).
- Acceso a terminal:
  - **Linux**: bash/zsh.
  - **macOS**: Terminal o iTerm2 (Docker Desktop instalado).
  - **Windows**: PowerShell o Git Bash (se recomienda WSL 2 para mejor compatibilidad).

## Preparación
1. Abre `docker-compose.yaml` y reemplaza `N8N_ENCRYPTION_KEY` por una cadena larga y segura.
2. Ajusta `GENERIC_TIMEZONE` si necesitas otra zona horaria.
3. Si usarás un reverse proxy, descomenta y completa `N8N_HOST`, `N8N_PROTOCOL` y `WEBHOOK_URL`.
4. Verifica la sección `volumes`:
   - Linux/macOS pueden usar la ruta relativa provista `./n8n_data`.
   - Windows debe usar una ruta absoluta (PowerShell acepta `/` como separador).
   - Windows con Git Bash/WSL necesita la ruta en formato `/c/Users/tu_usuario/n8n_data`.

## Ejecución

### Linux (bash/zsh)
1. Abre una terminal y ve al directorio del proyecto:
   ```bash
   cd /ruta/al/repositorio/n8n-instance
   ```
2. (Opcional) Obtén la última imagen configurada:
   ```bash
   docker compose pull
   ```
3. Inicia n8n en segundo plano:
   ```bash
   docker compose up -d
   ```

### macOS (Terminal/iTerm2)
1. Asegúrate de tener Docker Desktop corriendo.
2. En la terminal, entra al directorio del proyecto:
   ```bash
   cd /Users/tu_usuario/mis_repos/anschile/n8n-instance
   ```
3. Levanta la instancia:
   ```bash
   docker compose up -d
   ```

### Windows (PowerShell o Git Bash)
1. Abre PowerShell (o Git Bash si usas WSL/Docker Desktop).
2. Cambia al directorio del proyecto. Ejemplo en PowerShell:
   ```powershell
   cd C:\Users\tu_usuario\mis_repos\anschile\n8n-instance
   ```
3. Ajusta la ruta del volumen según tu shell:
   - PowerShell/CMD: `${USERPROFILE}/n8n_data`.
   - Git Bash/WSL: `/c/Users/tu_usuario/n8n_data`.
4. Inicia el servicio:
   ```powershell
   docker compose up -d
   ```

## Uso y mantenimiento
- Accede a n8n en `http://localhost:5678`.
- Consulta logs en vivo con:
  ```bash
  docker compose logs -f
  ```
- Detén la instancia:
  ```bash
  docker compose down
  ```
- Haz respaldos copiando la carpeta `n8n_data` o usando `n8n_data_backup`.
- Para actualizar n8n, cambia la etiqueta de la imagen (por ejemplo `n8nio/n8n:1.47.0`) y ejecuta:
  ```bash
  docker compose pull
  docker compose up -d
  ```

## Problemas comunes
- **Permisos en el volumen**: en Linux/macOS, asegúrate de que tu usuario pueda escribir en `n8n_data`. Puedes ajustar permisos con `chmod -R 700 n8n_data`.
- **Puertos en uso**: si otra app usa el `5678`, cambia la asignación de puertos en `docker-compose.yaml` (`"5678:5678"` → `"8080:5678"`, por ejemplo).
- **Variables sensibles**: nunca subas claves reales al repositorio. Usa `.env` o secretos en tu entorno de despliegue si se requiere.
