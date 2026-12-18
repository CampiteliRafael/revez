# Revisão técnica e documental do Revez

**Data:** 2026-12-17  
**Branch de trabalho:** `docs/structured-documentation`  
**Escopo:** revisão estática da documentação central, schema/migration, autenticação/autorização, criação/listagem de solicitações, configuração visual Web e inventário de execução registrado.  
**Limitação:** não foi executado código, banco, testes, lint, typecheck ou build nesta revisão. Os achados descrevem o snapshot inspecionado, não uma auditoria dinâmica ou certificação de segurança.

## 1. Resumo executivo

A fundação do Revez está organizada e existe uma primeira fatia de API/Web, mas o produto ainda não possui o ciclo operacional completo. A arquitetura multi-tenant foi aprovada e agora está documentada como alvo; ainda não existe no schema nem na API.

Os principais riscos são:
1. Ausência de isolamento organizacional no código atual.
2. Divergência entre a regra aprovada de visibilidade e a listagem implementada.
3. Divergência a investigar entre schema Prisma e migrations.
4. Provisionamento implícito de usuário na criação de solicitação, incompatível com o futuro vínculo administrativo de tenant.
5. Ausência de propagação de tenant em jobs, pois o Worker ainda é placeholder.
6. Design System formal inexistente no código/documentação, embora o Figma possua um frame de foundations.

## 2. Achados técnicos

### CRIT-01 — API não resolve nem aplica tenant

**Evidência:** o middleware de autenticação coloca em `req.user` apenas identidade e grupos; o controller de solicitações passa `userId` e papel; o caso de uso/repositório não recebe tenant. O schema Prisma não possui Tenant nem tenantId.

**Impacto:** após habilitar múltiplas empresas, usuários poderiam listar ou modificar dados de outra organização se a aplicação fosse expandida sem isolamento sistemático.

**Correção necessária:** implementar resolução de tenant pelo sub autenticado, contexto organizacional tipado, filtros obrigatórios nos repositórios, FKs compostas e testes negativos de acesso cruzado. Não liberar multi-tenancy em produção antes desses controles.

### HIGH-02 — Regra de listagem diverge do ADR-013

**Evidência:** o caso de uso filtra Solicitantes por createdById e não filtra Operadores por empresa. O ADR-013 determina que ambos os papéis visualizem todas as solicitações da empresa.

**Impacto:** comportamento incorreto para Solicitantes e risco de exposição ampla para Operadores quando houver mais de uma empresa.

**Correção necessária:** corrigir a implementação para que ambos consultem todas as solicitações do tenant autenticado. Solicitantes continuam comentando apenas nas próprias solicitações; não confundir permissão de leitura com permissão de escrita.

### HIGH-03 — Provisionamento automático de usuário no caminho de criação

**Evidência:** o repositório de criação faz upsert de User usando o sub autenticado se o usuário não existir.

**Impacto:** o fluxo atual pode criar usuário sem vínculo organizacional, contrariando o provisionamento administrativo aprovado e tornando impossível resolver tenant de forma segura apenas por identidade.

**Correção necessária:** remover o provisionamento implícito da operação de negócio quando o fluxo administrativo estiver implementado; a criação de solicitação deve exigir usuário previamente provisionado e associado a tenant. Tratar contas ausentes como falha de autenticação/autorização ou estado de provisionamento, conforme contrato a definir.

### HIGH-04 — Divergência schema/migration a investigar

**Evidência:** no schema atual, assigneeId/teamId são opcionais e dueDate usa tipo DATE; a migration inicial declara os campos de atribuição NOT NULL e dueDate TIMESTAMPTZ(3).

**Impacto:** risco de banco real não corresponder ao schema esperado, falhas de geração/execução de migration ou perda/conversão incorreta de prazo.

**Correção necessária:** revisar todas as migrations posteriores e o estado real do banco antes de criar a migration multi-tenant. Não editar migration já aplicada nem combinar correções de domínio sem plano de migração e backup.

### HIGH-05 — Identidade e papel dependem de configuração Keycloak ainda não validada

**Evidência:** API valida issuer, audience, assinatura e expiração; lê claim groups opcional e usa comparação exata com KEYCLOAK_OPERATORS_GROUP. Não foi validada a configuração real do realm, audience mapper e group mapper.

**Impacto:** Operadores podem ser classificados incorretamente se a claim não existir ou se o formato/caminho do grupo divergir. O comportamento de grupos ausentes atualmente resulta em lista vazia e classificação como Solicitante.

**Correção necessária:** configurar e testar realm/client/audience/groups no ambiente; validar que a ausência inesperada da claim não rebaixe silenciosamente privilégios em operações que exigem Operador. Manter Keycloak como IAM conforme ADR-013/ADR-015.

### HIGH-06 — Tenant suspenso exige bloqueio server-side por requisição

**Evidência:** o middleware atual apenas valida JWT e não consulta User/Tenant. O estado ACTIVE/SUSPENDED é uma decisão nova, ainda sem implementação.

**Impacto:** JWT emitido antes da suspensão continuaria válido até expirar se o backend não verificar o tenant.

**Correção necessária:** verificar estado do tenant em toda requisição protegida, incluindo estratégias de cache com invalidação que preservem o bloqueio imediato.

### HIGH-11 — Migração da identidade local do usuário

**Evidência:** atualmente User.id é preenchido diretamente com o sub do Keycloak. A arquitetura aprovada separa User.id (identificador interno) de User.keycloakSub (identidade externa única).

**Impacto:** a migração precisa criar identificadores internos e atualizar referências de Request.createdById, Request.assigneeId, Comment.authorId e RequestEvent.actorId sem perder vínculos.

**Correção necessária:** planejar backfill de keycloakSub, geração de novos User.id e atualização das FKs em uma migração transacional/testada com backup. Não executar como alteração simples de coluna.

### MED-07 — Inconsistências no modelo e na unicidade de equipe

**Evidência:** Team.name é globalmente único no schema atual. Com tenant, ainda não foi decidido se o nome deve ser único globalmente ou somente dentro de cada empresa.

**Impacto:** empresas distintas podem ser impedidas de usar nomes de equipe iguais, ou uma mudança apressada pode criar colisões.

**Correção necessária:** decidir a regra antes da migration. Não alterar unicidade por inferência.

### MED-08 — Testes não cobrem isolamento multi-tenant

**Evidência:** os testes existentes identificados usam mocks do Prisma; não há evidência de testes com duas empresas nem de FKs compostas.

**Impacto:** filtros omitidos e associações cruzadas podem passar despercebidos.

**Correção necessária:** criar testes de integração com PostgreSQL para duas empresas, IDs conhecidos de outro tenant, contagens/paginação, comentários, atribuição, eventos, suspensão e jobs.

### MED-09 — Worker e BullMQ ainda não estão implementados

**Evidência:** o Worker é placeholder e não foi localizada integração BullMQ no pacote.

**Impacto:** propagação de tenant, idempotência, retentativas e recuperação ainda não podem ser validadas.

**Correção necessária:** ao implementar, incluir tenantId no contexto do job, buscar dados por tenant, validar relações e impedir que reprocessamento sobrescreva revisão humana.

### MED-10 — OpenAPI e contrato completo ainda não foram localizados

**Evidência:** o documento de API descreve contratos necessários, mas a inspeção do status não localizou especificação OpenAPI.

**Impacto:** clientes Web/Mobile podem divergir do contrato real à medida que endpoints forem adicionados.

**Correção necessária:** decidir se OpenAPI será mantido como fonte contratual e gerar/verificar compatibilidade com schemas compartilhados. Não declarar OpenAPI implementado antes de localizar arquivo e validação.

## 3. Achados documentais

- A regra de leitura do ADR-013 estava marcada como pendente em `regras-de-negocio.md`, apesar de constar como confirmada no ADR.
- Segurança e modelo de dados descreviam D-01 como decisão pendente, embora as 16 decisões tenham sido aprovadas na conversa.
- Dicionário de dados ainda tratava Organization/Company e Membership como entidades candidatas; o modelo aprovado usa Tenant e conta única por empresa, sem membership multiempresa.
- Status da implementação ainda retratava D-01 como bloqueio decisório, em vez de decisão aprovada e implementação pendente.
- O Figma possui frame de foundations, mas não foi encontrado um documento formal de Design System nem tokens no CSS atual.
- A documentação deve distinguir sempre modelo-alvo aprovado de schema efetivamente implementado.

## 4. Design System

Foi criado `docs/06-design-system/design-system.md` como primeira especificação. Ele define semântica de tokens, componentes, estados, responsividade, acessibilidade, distinção visual de IA e governança. Valores exatos de cor e tipografia precisam ser extraídos do Figma antes de codificar; não foram inventados.

O Figma já indica fundo neutro, verde escuro e Inter. O CSS atual da Web usa Arial e não possui tokens, logo ainda não implementa essa direção.

## 5. Plano recomendado de correção

1. Resolver e testar a migração de dados/schema e criar Tenant + tenantId com FKs compostas.
2. Implementar provisionamento administrativo idempotente e vínculo sub → User → Tenant.
3. Adicionar contexto tenant no middleware e filtros obrigatórios nos repositórios.
4. Corrigir a listagem para respeitar a regra aprovada e aplicar isolamento por tenant.
5. Implementar estado ACTIVE/SUSPENDED e bloqueio imediato no backend.
6. Criar testes de integração de isolamento com duas empresas.
7. Implementar propagação tenant em jobs quando o Worker/BullMQ entrar no escopo de código.
8. Sincronizar tokens do Figma e criar componentes base Web/Mobile.
9. Completar OpenAPI/contratos e validar os fluxos Web, Mobile e Worker.

## 7. Validações executadas nesta revisão

- Inspeção estática de arquivos no GitHub: schema Prisma, migration inicial, middleware de autenticação, integração Keycloak, controller/use case/repositório de solicitações, CSS Web e documentos centrais.
- Comparação de branch: `docs/structured-documentation` estava 3 commits à frente de `main` e 0 atrás no início desta revisão.
- Não foram executados testes, lint, typecheck, build, Prisma validate, migrações ou execução de serviços.
- A verificação dinâmica de banco, Keycloak, Worker, Mobile, acessibilidade e renderização visual permanece pendente.

## 8. Arquivos técnicos de referência

- `apps/api/prisma/schema.prisma`
- `apps/api/prisma/migrations/20261111224300_init/migration.sql`
- `apps/api/src/auth/keycloak.ts`
- `apps/api/src/middleware/auth.ts`
- `apps/api/src/requests/requests-controller.ts`
- `apps/api/src/requests/requests-use-case.ts`
- `apps/api/src/requests/requests-repository.ts`
- `apps/web/src/app/globals.css`
