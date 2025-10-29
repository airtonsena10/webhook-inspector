## Webhook Inspector

Ferramenta para capturar e inspecionar requisições de webhooks, com API em Fastify e frontend em React (Vite). Inclui documentação automática da API e migrações com Drizzle ORM.

### Requisitos
- Node.js 20+
- pnpm 10+ (workspace)
- Docker (para banco PostgreSQL via Docker Compose)

### Estrutura do projeto
- `api`: API Fastify + Drizzle ORM
- `web`: Frontend React + Vite
