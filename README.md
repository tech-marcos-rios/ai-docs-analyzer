# AI Copy Generator

**Demo en vivo:** https://ai-docs.marcosrios.dev &nbsp;·&nbsp; **Repo:** [tech-marcos-rios/ai-docs-analyzer](https://github.com/tech-marcos-rios/ai-docs-analyzer)

Aplicación fullstack para generar descripciones de producto e-commerce (multi-idioma y multi-tono) con **streaming en tiempo real** mediante Server-Sent Events (SSE), arquitectura desacoplada para proveedores de IA y controles de costos y concurrencia pensados para producción.

[![Node.js](https://img.shields.io/badge/Node.js-22-339933)](https://nodejs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6)](https://www.typescriptlang.org)
[![Express](https://img.shields.io/badge/Express-5-000000)](https://expressjs.com)
[![Prisma](https://img.shields.io/badge/Prisma-7%20%2B%20PostgreSQL-2D3748)](https://www.prisma.io)
[![Next.js](https://img.shields.io/badge/Next.js-16-000000)](https://nextjs.org)
[![Claude API](https://img.shields.io/badge/AI-Claude%20API-D97757)](https://www.anthropic.com)
[![Tests](https://img.shields.io/badge/Tests-Vitest%20%2B%20Supertest-6E9F18)](api/tests/)

---

## Funcionalidades principales

- **Generación en streaming (SSE):** respuestas token-a-token desde `POST /api/generate` consumidas en el cliente con `fetch` + `ReadableStream`.
- **Proveedor de IA intercambiable (Strategy/Adapter):** interfaz `AiProvider` desacoplada del dominio; actualmente usa **Claude Haiku 4.5** (`@anthropic-ai/sdk`), permitiendo sumar otros proveedores (OpenAI/Gemini) sin modificar la lógica de aplicación.
- **Control de costos y concurrencia para producción:**
  - Tope de tokens de salida por generación (`MAX_OUTPUT_TOKENS = 500`).
  - Rate limiting por IP con `express-rate-limit` (**5 req/min** y **50 req/día**), con `TRUST_PROXY_HOPS` configurable detrás de Nginx/Caddy/Cloudflare.
  - Tope global diario compartido (**300 generaciones / 24 hs**) con **reserva atómica mediante `pg_advisory_xact_lock`** en PostgreSQL antes de abrir el stream SSE — evita *race conditions* entre requests concurrentes y descarta la reserva si la generación falla.
- **Historial aislado por visitante anónimo:** identificado mediante `X-Client-Id` (UUID en `localStorage`), sin requerir registro.
- **Exportación segura a CSV:** copiar al portapapeles o exportar historial a CSV con BOM UTF-8 (compatibilidad con Excel) y neutralización de *formula injection*.

---

## Arquitectura y stack

### Backend (`api/`)
- **Runtime y framework:** Node.js 22, TypeScript estricto, Express 5.
- **Arquitectura en capas (Clean Architecture):**
  - `src/domain/` — entidades de dominio (`Generation`).
  - `src/application/` — casos de uso (`GenerateCopyService`), puertos (`AiProvider`, `GenerationRepository`), DTOs con **Zod**, patrón `Result` y `promptBuilder`.
  - `src/infrastructure/` — `ClaudeProvider`, `PrismaGenerationRepository` (Prisma 7 + `@prisma/adapter-pg` + PostgreSQL) y logging estructurado con **Pino** (`pino` + `pino-http`).
  - `src/api/` — rutas HTTP/SSE, middlewares de seguridad (`helmet`, `cors`, rate limiters) y manejo centralizado de errores.
- **Testing:** 8 tests unitarios y de integración con **Vitest + Supertest** (`api/tests/`).

### Frontend (`web/`)
- **Next.js 16** (App Router) + **React 19** + **TypeScript** + **Tailwind CSS v4**.
- Formularios tipados con **React Hook Form + Zod** compartiendo el contrato de validación con el backend.
- Panel de historial en vivo con copia al portapapeles y export CSV.

---

## Endpoints de la API

| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/health` | Healthcheck del servicio (`{ "status": "ok" }`). |
| `POST` | `/api/generate` | Valida el payload y `X-Client-Id`, reserva cuota atómica y transmite eventos SSE (`chunk`, `done`, `error`). |
| `GET` | `/api/history` | Devuelve las últimas generaciones completadas del `X-Client-Id` enviado. |

---

## Seguridad

- Headers HTTP endurecidos con `helmet` y `cors` restringido a `CORS_ORIGIN`.
- Validación estricta de entrada con **Zod** en body y header `X-Client-Id`.
- Rate limiting por IP + cuota global diaria atómica en base de datos + límite de tokens de salida.
- Errores internos logueados estructuradamente con Pino sin exponer stack traces al cliente.
- Neutralización de *CSV formula injection* en exportaciones.
- Acceso a datos vía Prisma ORM (sin concatenación manual de SQL) y secretos exclusivamente por variables de entorno.

---

## Setup local

### Requisitos
- Node.js 20+ (recomendado 22)
- Docker Desktop (para PostgreSQL local)
- API key de Anthropic (`ANTHROPIC_API_KEY`)

### 1. Backend (`api/`)
```bash
cd api
npm install
docker compose -f docker-compose.dev.yml up -d   # PostgreSQL local (puerto 5435)
cp .env.example .env                             # completar ANTHROPIC_API_KEY
npx prisma generate
npx prisma migrate dev
npm run dev                                      # http://localhost:3000
```

Correr tests y lint del backend:
```bash
cd api
npm run lint
npm run build
npm test
```

### 2. Frontend (`web/`)
```bash
cd web
npm install
npm run dev                                      # http://localhost:5173
```

---

## Docker y CI/CD

- **Contenedores (`api/deploy/`):** `Dockerfile` multi-stage y `docker-compose.yml` con servicios `db` → `migrator` → `api`.
- **CI (`.github/workflows/ci.yml`):** en cada push y PR a `develop` / `master`, ejecuta `prisma generate`, lint, build y tests en `api/`, y lint + build en `web/`.
- **CD (`.github/workflows/deploy.yml`):** en push a `master`, compila y despliega automáticamente en VPS (Hetzner) vía SSH con Docker Compose; el frontend se despliega en Vercel.

## Git Flow

- `master` — producción (protegida: PR + CI en verde obligatorios).
- `develop` — integración (protegida).
- `feature/*` / `fix/*` / `docs/*` / `chore/*` → PR hacia `develop`; `release/*` / `hotfix/*` → promoción a `master`.

---

## Autor

**Marcos Ríos** — Senior Backend Software Engineer  
[Portfolio](https://marcosrios.dev) · [LinkedIn](https://www.linkedin.com/in/marcos-rios-dev/) · [GitHub](https://github.com/tech-marcos-rios)
