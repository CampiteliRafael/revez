# Status real da implementação

**Branch de documentação:** `docs/structured-documentation`  
**Commit de código-base inspecionado:** `669d1c038898939298dadaa6f58325c9ff3d818f` (código da branch permanece igual ao snapshot de `main`)  
**Data da revisão documental/técnica:** 17/12/2026  
**Natureza deste documento:** inventário baseado na árvore e nos arquivos do repositório; não representa execução de testes nesta inspeção.

> Este documento registra somente o que foi encontrado no código. Estrutura de pastas, dependências instaladas e requisitos documentados não comprovam uma funcionalidade operacional.

## 1. Resumo executivo

O projeto já possui fundação de monorepo, ambiente local para dependências, schema e migrations do banco, CI, autenticação da API com validação de JWT do Keycloak e uma primeira fatia da API para criar e listar solicitações. O Web possui inicialização do Keycloak, cliente HTTP, integração com perfil e formulário de criação.

O ciclo completo do produto ainda não está implementado. Mobile e Worker permanecem como placeholders; não há implementação encontrada de comentários, detalhes, atualização de solicitações, atribuição, IA, processamento por fila ou revisão humana de sugestões.

## 2. Inventário por componente

### Repositório e fundação

| Item | Estado observado | Evidência |
|---|---|---|
| Monorepo pnpm workspaces | Implementado como estrutura | `pnpm-workspace.yaml`, `package.json`, pastas `apps/` e `packages/` |
| TypeScript compartilhado | Configuração inicial | `tsconfig.base.json` e tsconfigs por pacote |
| Lint e formatação | Configurados | `eslint.config.mjs`, `.prettierrc.json`, scripts da raiz |
| CI | Workflow presente | `.github/workflows/ci.yml` |
| Docker Compose de dependências | Parcial | `compose.yaml` inicia PostgreSQL, Redis, Keycloak e Ollama; não inicia Web, API nem Worker |
| Variáveis de ambiente de exemplo | Parcial | `.env.example` contém PostgreSQL, Redis e Keycloak; não define configuração de execução completa das aplicações |
| Pacotes compartilhados | Inicial | `packages/contracts` contém contratos de solicitação |

### API

| Item | Estado observado | Evidência |
|---|---|---|
| Express e composição da aplicação | Implementado em nível inicial | `apps/api/src/app.ts` |
| Verificação de access token Keycloak | Implementada | `auth/keycloak.ts`, usando issuer, audience e JWKS |
| Middleware de autenticação | Implementado | `middleware/auth.ts` |
| Verificação de grupo Operador | Implementada | `middleware/require-operator.ts` |
| Endpoint de identidade | Implementado | `GET /me` |
| Endpoint de verificação Operador | Implementado | `GET /operator-check` |
| Criação de solicitação | Implementada em primeira versão | `POST /requests`, validação compartilhada, use case e repositório Prisma |
| Evento inicial de criação | Implementado | Repositório grava `REQUEST_CREATED` na mesma transação |
| Listagem paginada | Implementada em primeira versão | `GET /requests`, schema de query, paginação e ordenação por criação |
| Autorização/escopo da listagem | Parcial e divergente da regra aprovada | Solicitante é filtrado por `createdById`; Operador não recebe filtro de empresa/tenant |
| Consulta de detalhe | Não encontrada | Sem rota/handler de detalhe na árvore inspecionada |
| Atualização e transições de estado | Não encontrada | Sem rota/use case correspondente |
| Comentários | Não encontrada na API | Modelo existe no Prisma, mas não há endpoints/módulo |
| Atribuição de equipe/responsável | Não encontrada na API | Campos e relações existem no schema; fluxo não foi encontrado |
| Contrato OpenAPI | Não encontrado na árvore inspecionada | Não há arquivo/spec OpenAPI identificado |
| Tratamento padronizado de erros de domínio | Parcial | Há middleware de erro genérico; não foi identificado catálogo de erros de domínio |

### Web

| Item | Estado observado | Evidência |
|---|---|---|
| Next.js App Router e layout | Estrutura presente | `apps/web/src/app`, `layout.tsx` |
| Autenticação Keycloak | Implementada em nível inicial | `AuthProvider`, `check-sso`, PKCE S256, atualização de token |
| Cliente HTTP e erro de API | Implementados | `api/api-client.ts`, `api-error.ts` |
| Consulta de identidade | Implementada | `api/me.ts` |
| Integração de criação de solicitação | Implementada | `api/requests.ts` |
| Formulário de criação | Implementado em primeira versão | Título, descrição, categoria, prioridade e prazo |
| Página de solicitações | Parcial | Abre formulário e permite consultar perfil; não apresenta fila real |
| Login/entrada pública | Estrutura inicial presente | `app/(public)/login` |
| Fila com busca/filtros | Não encontrada na interface atual | A página inspecionada não consome listagem |
| Detalhe, comentários e histórico | Não encontrados na interface | Sem telas/fluxos correspondentes identificados |
| Atualização/atribuição | Não encontrada na interface | Sem ações correspondentes identificadas |
| Revisão de rascunho com IA | Não encontrada | Sem integração de IA identificada |
| Revisão de triagem de IA | Não encontrada | Sem integração de IA identificada |
| Indicadores operacionais | Não encontrados como funcionalidade integrada | A visão de produto está especificada, mas não foi encontrada integração de métricas |

### Mobile, Worker e IA

| Item | Estado observado | Evidência |
|---|---|---|
| Aplicação Mobile | Placeholder | `apps/mobile/src/index.ts` contém apenas export vazio; package sem scripts de execução ou dependências de app |
| Autenticação Mobile | Não implementada | Não encontrada |
| Fila/solicitações Mobile | Não implementada | Não encontrada |
| Worker | Placeholder | `apps/worker/src/index.ts` contém apenas export vazio |
| Integração BullMQ | Não encontrada | Dependência e código de worker não identificados no pacote |
| Jobs, retentativas e idempotência | Não implementados | Não encontrados |
| Provedor Ollama integrado | Serviço configurado no Compose, integração de aplicação não encontrada | Não há adaptador/cliente de inferência identificado |
| Sugestões de IA e revisão humana | Não implementadas | Não há modelo `AiSuggestion` nem fluxo correspondente no código inspecionado |
| Avaliação de IA | Não implementada | Dataset, script e relatório não encontrados |

## 3. Persistência atual

O schema Prisma contém as entidades:

- `User`
- `Team`
- `Request`
- `Comment`
- `RequestEvent`

O modelo `Request` possui título, descrição, categoria, prioridade, prazo, estado, criador, responsável opcional e equipe opcional. O histórico `RequestEvent` permite armazenar ação, payload JSON, solicitação, ator opcional e data.

Foram identificadas três migrations: inicial, atribuição opcional e armazenamento do prazo como data. Não foi identificado modelo de sugestão de IA nem entidade Tenant/tenantId no schema atual. A multi-tenancy foi aprovada como arquitetura-alvo, mas ainda não foi implementada.

A existência de modelos de comentário e equipe não significa que os respectivos casos de uso estejam implementados.

## 4. Testes existentes no repositório

Foram encontrados arquivos de teste Vitest para:
- aplicação/API com Supertest;
- criação e listagem nos use cases;
- repositório de solicitações;
- cliente HTTP e chamadas Web de identidade/solicitações.

Os testes do repositório usam mocks do Prisma; os testes HTTP também mockam integrações. Isso comprova a presença de cenários automatizados no código, mas não comprova que foram executados nesta inspeção nem substitui testes de integração com PostgreSQL real, testes E2E ou validação manual do fluxo completo.

**Não foram executados testes, lint, typecheck ou build durante a elaboração deste inventário.**

## 5. Divergências e riscos que precisam ser resolvidos

### D-01 — Multi-tenancy aprovada, implementação pendente

A decisão de arquitetura está aprovada e registrada na [ADR-015](../02-arquitetura/decisoes-tecnicas.md#adr-015--multi-tenancy-compartilhado). O código atual ainda não possui Tenant, tenantId, resolução do tenant pelo sub, filtros de repositório ou constraints compostas.

A regra de leitura também está aprovada: Solicitantes e Operadores visualizam todas as solicitações da própria empresa. O caso de uso atual restringe Solicitantes por createdById e não limita Operadores por tenant. Corrigir essa divergência é trabalho de implementação, não nova decisão de produto.

### D-02 — Fluxo inicial da solicitação

O endpoint de criação e listagem existem, mas o restante do ciclo — detalhe, comentário, atribuição, atualização, transições e histórico das mudanças — não foi encontrado.

### D-03 — Integração de autenticação entre clientes e API

A API valida issuer, audience e JWKS e lê a claim `groups`. A configuração real do realm, client, audience mapper, grupo e claims precisa ser validada em ambiente local. A integração Web tem inicialização Keycloak, mas o fluxo completo de sessão e autorização por tela ainda não está demonstrado.

### D-04 — Ambiente local incompleto

O Compose atual sobe dependências de infraestrutura, mas não sobe os processos de aplicação. O worker também não está implementado. O guia de execução deve diferenciar serviços disponíveis de serviços apenas planejados.

### D-05 — Especificação e código não estão sincronizados em todos os pontos

A documentação descreve funcionalidades futuras e regras mais amplas do que as implementadas. Este status passa a ser a referência de progresso até nova inspeção.

## 6. Próximas entregas recomendadas

1. Planejar e validar migração multi-tenant: Tenant, tenantId, preenchimento dos dados existentes, FKs compostas e divergências de schema/migration.
2. Implementar provisionamento administrativo e vínculo sub → User → Tenant.
3. Implementar contexto organizacional no middleware e filtros obrigatórios em todos os repositórios; corrigir listagem conforme ADR-013.
4. Validar realm/client/audience/group mapper do Keycloak em ambiente real.
5. Completar API de detalhes, comentários, atualização, transições e atribuição, com histórico e autorização.
6. Completar a fila Web usando a API real; depois detalhe e ações.
7. Completar Mobile após estabilizar contratos e fluxo principal.
8. Implementar Worker/fila e integração Ollama, com idempotência, falhas e propagação de tenant.
9. Implementar avaliação de IA, métricas, E2E e operação local integrada.

A revisão estática e os achados detalhados estão em [revisão técnica e documental](../05-governanca/revisao-tecnica-e-documental.md).

A decomposição detalhada e os critérios por história permanecem no [plano e backlog](plano-e-backlog.md).

## 7. Como atualizar este documento

- Atualizar após cada marco vertical validado, não a cada pequena edição de arquivo.
- Registrar evidência concreta: caminho de código, endpoint, migration, teste ou execução.
- Separar “implementado no código” de “validado em execução”.
- Registrar divergências com identificadores D-xx e remover somente quando houver decisão e evidência.
- Reinspecionar a branch/commit atual antes de declarar o estado atualizado.
