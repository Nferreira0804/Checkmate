# AGENTS.md — Checkmate (Práctica Sprint 0)

## 1. Descripción del producto
Checkmate es una plataforma open-source de monitoreo de infraestructura y disponibilidad (uptime). Permite supervisar servidores, endpoints HTTP/HTTPS, tiempos de respuesta y enviar alertas en tiempo real ante caídas o degradación de servicios.

## 2. Stack tecnológico
- **Frontend:** React, TypeScript
- **Backend:** Node.js, Express
- **Base de datos y caché:** MongoDB, Redis
- **Infraestructura y contenedores:** Docker, Docker Compose

## 3. Estructura del repositorio
- `client/` (o frontend): Interfaz web, paneles de métricas y configuración de monitores.
- `server/` (o backend): API REST, workers de verificación periódica y sistema de notificaciones.
- `docker/`: Archivos de configuración de contenedores y despliegue.
- `docs/`: Documentación funcional y técnica del proyecto (incluyendo `PRD.md`).

## 4. Comandos principales
- Levantar servicios con Docker: `docker compose up -d --wait`
- Ver estado de contenedores: `docker compose ps`
- Detener servicios: `docker compose down`

## 5. Flujo de trabajo y convenciones
- **Ramas:** Nunca hacer push directo a `main`. Crear ramas descriptivas (`feat/...`, `fix/...`, `docs/...`, `chore/...`).
- **Commits:** Usar mensajes claros siguiendo Conventional Commits (`docs:`, `feat:`, `fix:`, `refactor:`).
- **Pull Requests:** Todo cambio debe integrarse mediante Pull Request hacia `main` con los checks de CI en verde.

## 6. Reglas para agentes y colaboradores
- No incluir credenciales, tokens ni archivos `.env` con datos reales en el control de versiones.
- Mantener la coherencia con el tipado estricto de TypeScript y las convenciones existentes en cada módulo.
- Documentar en `docs/` cualquier cambio relevante en requisitos o arquitectura.