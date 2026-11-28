# 📝 AFFiNE Self-Hosted

[![GitHub Stars](https://img.shields.io/github/stars/toeverything/AFFiNE?style=for-the-badge&logo=github)](https://github.com/toeverything/AFFiNE)
[![Docker Pulls](https://img.shields.io/docker/pulls/toeverything/affine-self-hosted?style=for-the-badge&logo=docker)](https://hub.docker.com/r/toeverything/affine-self-hosted)
[![License](https://img.shields.io/github/license/toeverything/AFFiNE?style=for-the-badge)](https://github.com/toeverything/AFFiNE/blob/main/LICENSE)

## 📋 Descripción general

**AFFiNE** es una base de conocimiento de nueva generación que combina planificación, organización y creación en una sola plataforma. Diseñada como alternativa open source a Notion y Miro, destaca por su arquitectura **local-first**: los datos residen en el disco del usuario, con sincronización en tiempo real opcional entre dispositivos.

El proyecto está desarrollado en **TypeScript y Rust**, utiliza **CRDT (Yjs)** para la consistencia de datos y **BlockSuite** como motor de edición colaborativa. La edición Community es gratuita y se distribuye bajo licencia **MIT**, permitiendo autoalojamiento completo mediante Docker.

> 🎥 **Vídeo tutorial**: [Cómo instalar y usar AFFiNE en YouTube](https://www.youtube.com/@GENBYTE)

## ✨ Características principales

- **Lienzo unificado para bloques de cualquier tipo**: Mezcla en un mismo espacio texto enriquecido, sticky notes, páginas web embebidas, bases de datos multi-vista, páginas enlazadas, formas geométricas y diapositivas, sin separar documento de pizarra.
- **IA multimodal integrada (AFFiNE AI)**: Asistente capaz de generar informes profesionales, convertir esquemas en presentaciones, resumir artículos en mapas mentales, organizar planes de tareas y prototipar aplicaciones o páginas web desde una sola instrucción.
- **Local-first con colaboración en tiempo real**: Los datos permanecen en el dispositivo del usuario; la sincronización y edición colaborativa funcionan tanto en web como en clientes multiplataforma gracias a CRDT (Yjs) y al motor OctoBase escrito en Rust.
- **Autoalojamiento y extensibilidad**: Imagen Docker oficial para despliegue propio; arquitectura basada en BlockSuite que permitirá plugins y bloques de terceros.
- **Plantillas listas para usar**: Catálogo de plantillas comunitarias (tableros de visión, planificadores, notas Cornell, diarios de lectura, planificadores ADHD, itinerarios, etc.) accesibles desde [affine.pro/templates](https://affine.pro/templates).
- **Ecosistema técnico abierto**: Construido sobre BlockSuite (editor colaborativo), y-octo (CRDT nativo en Rust), OctoBase (base de datos local-first), Electron (apps de escritorio), React, Vite y Jotai (gestión de estado).

## 📋 Requisitos del sistema

- **Node.js** = 22.12.0 - 23.0.0 (según package.json del monorepo)
- **Docker** y **Docker Compose** para despliegue en contenedores
- **Sistema operativo** compatible con Electron (Linux, macOS, Windows) para clientes de escritorio
- **Navegador moderno** para versión web
- **Rust toolchain** (definido en `rust-toolchain.toml`) para compilación desde código fuente
- **PostgreSQL** (recomendado para persistencia en producción)
- **Almacenamiento S3 compatible** (opcional, para objetos y archivos)

## 🐳 Instalación

### Despliegue rápido con Docker Compose (recomendado)

```bash
# Crear directorio del proyecto
mkdir -p affine-self-hosted && cd affine-self-hosted

# Crear archivo docker-compose.yml
cat > docker-compose.yml << 'EOF'
version: '3.8'

services:
  affine:
    image: ghcr.io/toeverything/affine-self-hosted:latest
    container_name: affine-app
    restart: unless-stopped
    ports:
      - "3010:3010"
    environment:
      - DATABASE_URL=postgresql://affine:affine@db:5432/affine
      - STORAGE_TYPE=local
      - ENCRYPTION_KEY=${ENCRYPTION_KEY}
      - PUBLIC_URL=${PUBLIC_URL}
    volumes:
      - affine-storage:/usr/src/app/storage
    depends_on:
      - db
    networks:
      - affine-network

  db:
    image: postgres:16-alpine
    container_name: affine-db
    restart: unless-stopped
    environment:
      - POSTGRES_USER=affine
      - POSTGRES_PASSWORD=affine
      - POSTGRES_DB=affine
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - affine-network

volumes:
  affine-storage:
  postgres-data:

networks:
  affine-network:
    driver: bridge
EOF

# Generar clave de cifrado (32 bytes en base64)
ENCRYPTION_KEY=$(openssl rand -base64 32)

# Crear archivo .env
cat > .env << EOF
ENCRYPTION_KEY=${ENCRYPTION_KEY}
PUBLIC_URL=http://localhost:3010
EOF

# Levantar servicios
docker compose up -d
```

### Desarrollo local (monorepo con Yarn 4)

```bash
# Clonar repositorio
git clone https://github.com/toeverything/AFFiNE.git
cd AFFiNE

# Instalar dependencias
yarn install

# Iniciar entorno de desarrollo
yarn dev
```

### GitHub Codespaces

1. Ir a [github.com/toeverything/AFFiNE](https://github.com/toeverything/AFFiNE)
2. Botón **Code** → **Create codespace on master**
3. Esperar a que se configure el entorno preconstruido

## ⚙️ Configuración

1. **Variables de entorno obligatorias**:
   - `ENCRYPTION_KEY`: Clave de 32 bytes en base64 para cifrado de datos (generar con `openssl rand -base64 32`)
   - `PUBLIC_URL`: URL pública donde será accesible AFFiNE (ej. `https://affine.midominio.com`)

2. **Base de datos (PostgreSQL)**:
   - `DATABASE_URL`: Cadena de conexión PostgreSQL (ej. `postgresql://user:pass@db:5432/affine`)

3. **Almacenamiento de objetos**:
   - `STORAGE_TYPE`: `local` (por defecto) o `s3`
   - Si `s3`: `S3_ENDPOINT`, `S3_BUCKET`, `S3_ACCESS_KEY`, `S3_SECRET_KEY`, `S3_REGION`

4. **Autenticación y correo**:
   - Configurar OAuth (GitHub, Google, etc.) y SMTP para emails según [docs oficiales](https://docs.affine.pro/self-host-affine)

5. **Telemetría y observabilidad**:
   - Variables para OpenTelemetry, logging drivers, etc. (opcional)

## 🚀 Primeros pasos

1. **Clonar o crear directorio** para el despliegue y posicionarse en él
2. **Generar clave de cifrado** segura: `openssl rand -base64 32`
3. **Crear archivo `.env`** con `ENCRYPTION_KEY` y `PUBLIC_URL`
4. **Crear `docker-compose.yml`** con la configuración deseada (ver sección Instalación)
5. **Levantar contenedores**: `docker compose up -d`
6. **Verificar logs**: `docker logs -f affine-app` hasta ver "Server ready"
7. **Acceder a la interfaz** en `http://localhost:3010` (o tu `PUBLIC_URL`)
8. **Crear cuenta inicial** y comenzar a usar AFFiNE

## 💡 Casos de uso

- **Gestión de conocimiento personal y de equipo**: Wiki, notas, documentación técnica
- **Planificación visual con pizarra infinita**: Mapas mentales, diagramas, tableros Kanban
- **Bases de datos multi-vista integradas**: Tabla, kanban, galería, lista dentro de documentos
- **Creación de presentaciones y diapositivas** a partir de esquemas
- **Colaboración en tiempo real** con propiedad de datos local-first
- **Prototipado rápido de ideas** con asistencia de IA generativa
- **Sustitución self-hosted de Notion y Miro** con control total de datos

## 🔒 Acceso remoto seguro

Para exponer AFFiNE de forma segura en internet:

- **Reverse proxy** (Nginx, Traefik, Caddy) con terminación TLS
- **Autenticación adicional**: Authelia, Authentik o Cloudflare Access
- **VPN** (WireGuard, Tailscale) para acceso solo a red privada
- **Configurar `PUBLIC_URL`** con HTTPS en `.env`
- **Habilitar HSTS y headers de seguridad** en el proxy

## 🛠️ Gestión y mantenimiento

### Copias de seguridad

```bash
# Backup PostgreSQL
docker exec -t affine-db pg_dump -U affine affine > backup_$(date +%F).sql

# Backup volúmenes (storage local)
docker run --rm -v affine-self-hosted_affine-storage:/data -v $(pwd):/backup alpine tar czf /backup/affine-storage_$(date +%F).tar.gz -C /data .
```

### Logs y observabilidad

```bash
# Ver logs en tiempo real
docker logs -f affine-app

# Logs estructurados (JSON) para agregación (Loki, ELK, etc.)
docker logs --tail 100 affine-app
```

### Actualización de imagen Docker

```bash
# Descargar última imagen
docker pull ghcr.io/toeverything/affine-self-hosted:latest

# Recrear contenedores manteniendo volúmenes
docker compose down
docker compose up -d
```

### Migraciones de esquema

Gestionadas internamente por **Prisma** (`@prisma/client`, `@prisma/engines`). Al actualizar versión, las migraciones se aplican automáticamente al iniciar el contenedor si la base de datos está accesible. **No se requiere comando manual**.

### Compilación desde código fuente

```bash
# Ver docs/BUILDING.md en el repositorio
# Requiere: Node.js 22.x, Rust (toolchain definido), pnpm/yarn 4
git clone https://github.com/toeverything/AFFiNE.git
cd AFFiNE
yarn install
yarn build
```

## 📝 Licencia

**MIT License** - Copyright (c) 2023-present toeverything

[Ver licencia completa](https://github.com/toeverything/AFFiNE/blob/main/LICENSE)

---

> 📖 **Artículo original**: [AFFiNE: La alternativa open source a Notion y Miro con enfoque local-first](https://genbyte.blogspot.com/2026/11/affine-la-alternativa-open-source.html)  
> 🎥 **Canal YouTube**: [GENBYTE](https://www.youtube.com/@GENBYTE)  
> 💬 **Comunidad Discord**: [affine.pro/redirect/discord](https://affine.pro/redirect/discord)  
> ⭐ **Apoya el proyecto**: [GitHub Stars](https://github.com/toeverything/AFFiNE) | [Ko-fi](https://ko-fi.com/genbyte)