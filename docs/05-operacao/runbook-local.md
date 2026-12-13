# Runbook de desenvolvimento local

**Escopo:** ambiente de desenvolvimento. Não é um runbook de produção.

## 1. Preparar o ambiente

Na raiz do repositório, com Node.js, Corepack/pnpm e Docker Desktop/Engine instalados:

```powershell
Copy-Item .env.example .env
corepack pnpm install
docker compose up -d
docker compose ps
```

Verifique se PostgreSQL, Redis, Keycloak e Ollama estão em execução. A lista exata de serviços e portas está em [ambiente local](ambiente-local.md).

## 2. Verificar scripts reais antes de executar

Os comandos agregados definidos na raiz incluem:

```powershell
corepack pnpm workspace:list
corepack pnpm check
```

Antes de iniciar cada aplicação, conferir scripts e dependências do respectivo `package.json`. Não presumir que Web, API ou Worker estejam incluídos no Compose: no snapshot analisado, não estão.

## 3. Banco de dados

1. Confirmar `DATABASE_URL` no `.env`.
2. Conferir `apps/api/package.json` para scripts Prisma.
3. Validar schema.
4. Aplicar migrations conforme o fluxo do pacote.
5. Executar seed somente se houver script e dados fictícios versionados.

Não executar reset destrutivo em banco com dados que precisem ser preservados.

## 4. Keycloak

A API depende de issuer, audience e grupo configurados. Conferir realm/client, URL de issuer alcançável pelo processo API e claim `groups` no access token. O Compose não comprova que realm, usuários ou mappers já foram provisionados.

## 5. Diagnóstico básico

| Sintoma | Verificação |
|---|---|
| API não inicia | Variáveis obrigatórias, dependências, porta e logs |
| JWT retorna 401 | Issuer, audience, assinatura, expiração, JWKS e formato Bearer |
| Usuário não reconhecido como Operador | Claim groups e valor de KEYCLOAK_OPERATORS_GROUP |
| Prisma não conecta | DATABASE_URL, host/porta e health do PostgreSQL |
| Redis indisponível | Porta, container e configuração |
| Ollama não responde | Container, disponibilidade do modelo e rede interna |
| pnpm falha | Corepack, versão declarada, lockfile e instalação |

## 6. Encerrar

```powershell
docker compose down
```

Volumes são preservados por padrão. Não usar `docker compose down -v` sem intenção explícita de apagar dados locais.

## 7. Limitações conhecidas

- Não há ambiente de produção descrito.
- Não há backup/restore de produção definido.
- Não há procedimento de deploy/rollback.
- O Worker ainda é placeholder.
- Ollama não tem modelo selecionado nem integração de aplicação comprovada.
- Provisionamento de realm Keycloak não está automatizado no snapshot analisado.

Atualizar este runbook quando serviços, comandos, portas, scripts ou procedimentos mudarem.
