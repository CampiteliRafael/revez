# Ambiente local do Revez

**Estado verificado:** infraestrutura de dependências no Docker Compose; aplicações Web, API e Worker não são iniciadas pelo Compose atual.

## 1. Pré-requisitos

- Node.js compatível com o projeto.
- Corepack habilitado.
- pnpm na versão declarada pelo `package.json`.
- Docker Engine/Desktop com Docker Compose.
- Arquivo `.env` local derivado de `.env.example`.

## 2. Serviços atualmente definidos no Compose

| Serviço | Imagem | Porta publicada | Persistência |
|---|---|---|---|
| PostgreSQL | postgres:17-alpine | 127.0.0.1:5432 (configurável) | Volume `postgres_data` |
| Redis | redis:7-alpine | 127.0.0.1:6379 (configurável) | Volume `redis_data`, AOF habilitado |
| Keycloak | quay.io/keycloak/keycloak:26.8.2 | 127.0.0.1:8080 | Volume `keycloak_data` |
| Ollama | ollama/ollama:latest | Sem porta publicada | Volume `ollama_data` |

O Compose não contém atualmente os serviços Web, API ou Worker. O serviço Ollama está presente, mas não há integração de aplicação comprovada no código atual.

## 3. Preparação

No PowerShell, na raiz do repositório:

```powershell
Copy-Item .env.example .env
corepack pnpm install
docker compose up -d
docker compose ps
```

Os valores de exemplo são exclusivos para desenvolvimento local. Não reutilize credenciais de exemplo em ambientes compartilhados ou publicados.

Se alterar `POSTGRES_PORT`, atualize a porta de host na variável `DATABASE_URL` do arquivo `.env`.

## 4. Banco de dados

O schema está em `apps/api/prisma/schema.prisma`; a configuração do Prisma está em `apps/api/prisma.config.ts`. O projeto mantém migrations em `apps/api/prisma/migrations`.

Após configurar o banco e a URL:

```powershell
corepack pnpm --filter @revez/api prisma:validate
```

A aplicação das migrations e a geração do cliente devem seguir os scripts existentes no pacote da API. Consulte `apps/api/package.json` antes de executar comandos que não estejam listados aqui.

## 5. Verificações do monorepo

```powershell
corepack pnpm workspace:list
corepack pnpm check
```

O comando `check` agrega lint, typecheck, testes configurados e verificação de formatação. A execução pode não cobrir pacotes sem scripts de teste ou funcionalidades ainda não implementadas.

## 6. Keycloak

A API exige:
- `KEYCLOAK_ISSUER`;
- `KEYCLOAK_AUDIENCE`;
- `KEYCLOAK_OPERATORS_GROUP`.

O issuer e audience precisam corresponder à configuração real do realm e client. A claim `groups` deve estar presente no access token com o grupo de Operadores esperado. A configuração de realm/client, usuários e mappers deve ser documentada quando for automatizada; não assumir que a imagem em execução já contém essa configuração.

## 7. Limitações atuais

- Compose sobe infraestrutura, não os processos da aplicação.
- Não há Worker funcional para consumir Redis/BullMQ.
- Não há modelo Ollama escolhido nem download/validação automatizados.
- A configuração completa de realm Keycloak não está versionada como artefato de provisionamento.
- Não há configuração de produção ou deploy documentada neste arquivo.

Atualizar este documento quando comandos, portas, serviços, volumes, dependências ou estratégia de configuração forem alterados.
