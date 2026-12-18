# Dicionário de dados

**Fonte do schema atual:** `apps/api/prisma/schema.prisma`.  
**Objetivo:** explicar o significado dos campos e distinguir entidades existentes de entidades planejadas.

## 1. Entidades existentes

### User

| Campo | Tipo conceitual | Regra |
|---|---|---|
| id | string | Identificador local associado ao `sub` do Keycloak |
| email | string opcional | Único quando informado |
| displayName | string opcional | Nome de exibição |
| createdAt / updatedAt | timestamp | Controle de criação/atualização |

Não existe atualmente relação de membership com empresa ou equipe no modelo User.

### Team

| Campo | Tipo conceitual | Regra |
|---|---|---|
| id | string | CUID gerado |
| name | string | Único globalmente no schema atual |
| createdAt / updatedAt | timestamp | Controle de criação/atualização |

A unicidade global de nome e a ausência de empresa devem ser revistas após a decisão D-01.

### Request

| Campo | Tipo | Obrigatório | Significado |
|---|---|---:|---|
| id | string | Sim | Identificador CUID |
| title | string | Sim | Título |
| description | string | Sim | Descrição |
| category | enum RequestCategory | Sim | Categoria |
| priority | enum RequestPriority | Sim | Prioridade |
| dueDate | PostgreSQL DATE | Sim | Prazo civil, sem horário |
| status | enum RequestStatus | Sim | Estado, padrão NEW |
| createdById | string | Sim | Usuário criador |
| assigneeId | string | Não | Responsável atual |
| teamId | string | Não | Equipe atual |
| createdAt / updatedAt | timestamptz | Sim | Instantes gerenciados pelo banco/Prisma |

Índices atuais: status+createdAt, category, assigneeId+status e teamId+status.

### Comment

| Campo | Tipo | Obrigatório | Significado |
|---|---|---:|---|
| id | string | Sim | Identificador CUID |
| content | string | Sim | Conteúdo |
| requestId | string | Sim | Solicitação associada |
| authorId | string | Sim | Autor |
| createdAt | timestamptz | Sim | Instante de criação |

Existe índice por requestId+createdAt. Regras de edição, exclusão e retenção ainda não foram definidas.

### RequestEvent

| Campo | Tipo | Obrigatório | Significado |
|---|---|---:|---|
| id | string | Sim | Identificador CUID |
| action | string | Sim | Tipo de evento |
| payload | JSON | Não | Dados mínimos da mudança |
| requestId | string | Sim | Solicitação associada |
| actorId | string | Não | Usuário responsável; nulo para eventos de sistema se permitido |
| createdAt | timestamptz | Sim | Instante |

Existe índice por requestId+createdAt. A criação da solicitação já gera `REQUEST_CREATED`.

## 2. Enums

| Enum | Valores atuais |
|---|---|
| RequestCategory | IT, INFRASTRUCTURE, ADMINISTRATIVE, PURCHASES, HR |
| RequestPriority | LOW, MEDIUM, HIGH |
| RequestStatus | NEW, IN_PROGRESS, WAITING, COMPLETED |

Não alterar enum sem revisar contratos, dados existentes, filtros, UI e testes.

## 3. Modelo multi-tenant aprovado (alvo; não confundir com schema atual)

A [ADR-015](decisoes-tecnicas.md#adr-015--multi-tenancy-compartilhado) aprova o seguinte conjunto de campos organizacionais:

| Entidade | Campo | Regra |
|---|---|---|
| Tenant | id | Identificador interno imutável |
| Tenant | slug | Identificador administrativo exclusivo |
| Tenant | status | ACTIVE ou SUSPENDED |
| User | tenantId | Obrigatório; cada conta pertence a uma empresa |
| User | keycloakSub | Identidade externa do Keycloak; unicidade global |
| Team | tenantId | Obrigatório |
| Request | tenantId | Obrigatório |
| Comment | tenantId | Obrigatório |
| RequestEvent | tenantId | Obrigatório |

O e-mail continua globalmente único. O tenantId não será aceito como autoridade a partir do cliente; será resolvido no backend pelo sub autenticado. A estrutura acima é alvo aprovado, não representa colunas já existentes no Prisma.

As FKs compostas devem assegurar que as relações entre Request, User, Team, Comment e RequestEvent permaneçam dentro do mesmo tenant. Ver [modelo de dados](modelo-de-dados.md) e [segurança](seguranca-e-autorizacao.md).

## 4. Entidades ainda não implementadas

| Entidade candidata | Motivo | Dependência |
|---|---|---|
| Tenant | Empresa e fronteira de isolamento dos dados | Aprovado na ADR-015; implementação pendente |
| Membership de equipe | Associação opcional de usuários a equipes, se exigida pelas regras de atribuição | Regra ainda pendente; não representa associação de tenant |
| AiSuggestion | Persistir análise, versão, estado e revisão humana | Contrato de IA aprovado |
| AiJob/Outbox | Recuperação da publicação e rastreabilidade, se necessário | Decisão sobre consistência de publicação |
| RequestEmbedding | Busca semântica | Fora do MVP; avaliar caso de uso e pgvector |

A existência de uma entidade candidata neste documento não autoriza criar migration. Aprovar o domínio e a decisão técnica primeiro.

## 5. Integridade e evolução

- IDs de usuário devem derivar da identidade validada.
- Relações de solicitação, equipe, responsável e organização precisam ser validadas no servidor.
- Exclusões físicas devem respeitar as relações com histórico; política ainda pendente.
- Migrations devem ser pequenas, revisadas e testadas contra banco vazio e dados existentes.
- Índices devem responder a consultas reais observadas, evitando antecipar otimizações sem evidência.
- Campos JSON devem ter schema de aplicação documentado e validação, mesmo que o banco aceite JSON genérico.


## 6. Divergências conhecidas entre schema e migration

A revisão identificou divergência entre opcionalidade de Request.assigneeId/Request.teamId e o tipo de Request.dueDate no Prisma versus migration inicial. A unicidade global de Team.name também precisa ser reavaliada após tenant. Conferir migrations subsequentes e banco real antes de qualquer alteração.
