# Revez

Plataforma para organizar solicitações de trabalho entre pessoas e equipes, com clientes Web e Mobile, API compartilhada, persistência centralizada e assistência de IA com revisão humana.

**A documentação oficial do projeto está em [docs/README.md](docs/README.md).** Esse é o ponto de entrada para visão do produto, requisitos, arquitetura, decisões, backlog, status real, qualidade e operação.

## Início rápido

Pré-requisitos: Node.js, Corepack/pnpm e Docker com Docker Compose.

```powershell
Copy-Item .env.example .env
corepack pnpm install
docker compose up -d
docker compose ps
```

Para listar os workspaces e executar as verificações configuradas:

```powershell
corepack pnpm workspace:list
corepack pnpm check
```

O Compose atual inicia PostgreSQL, Redis, Keycloak e Ollama. Web, API e Worker ainda precisam ser iniciados separadamente conforme os scripts de cada pacote. Consulte [ambiente local](docs/05-operacao/ambiente-local.md).

## Repositório

- Monorepo pnpm: `apps/web`, `apps/mobile`, `apps/api`, `apps/worker`, `packages/contracts`.
- Branch principal: `main`.
- Design de referência: [Revez — Produto Web e Mobile no Figma](https://www.figma.com/design/VbycOebaX2iUbyfC6WbkLW).

## Importante

A documentação descreve o comportamento esperado e as decisões aprovadas. Ela não comprova que uma funcionalidade esteja implementada ou validada. Consulte sempre o [status real da implementação](docs/03-entrega/status-implementacao.md) e confira o código antes de iniciar uma tarefa.
