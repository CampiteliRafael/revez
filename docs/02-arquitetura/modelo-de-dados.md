# Modelo de dados do Revez

> Para a descrição campo a campo, consultar o [dicionário de dados](dicionario-de-dados.md). Este documento resume entidades e lacunas de domínio; o schema Prisma continua sendo a referência do estado implementado.


**Fonte do estado implementado:** `apps/api/prisma/schema.prisma` e migrations na branch `docs/structured-documentation`; o schema ainda representa o modelo pré-multi-tenant.  
**Escopo:** inventário do schema atual e lacunas em relação ao produto; não substitui Prisma nem migrations.

## 1. Entidades encontradas

| Entidade | Responsabilidade atual | Relações principais |
|---|---|---|
| User | Identidade local referenciada pelo subject do Keycloak; perfil opcional | Solicitações criadas/atribuídas, comentários e eventos |
| Team | Agrupamento de trabalho | Solicitações atribuídas à equipe |
| Request | Solicitação de trabalho | Criador, responsável opcional, equipe opcional, comentários e eventos |
| Comment | Comentário associado à solicitação e autor | Request e User |
| RequestEvent | Registro de ação/histórico | Request e ator opcional |

## 2. Campos relevantes de Request

- `id`: identificador CUID.
- `title`, `description`: conteúdo principal.
- `category`: enum com IT, INFRASTRUCTURE, ADMINISTRATIVE, PURCHASES e HR.
- `priority`: enum LOW, MEDIUM e HIGH.
- `dueDate`: coluna PostgreSQL DATE.
- `status`: enum NEW, IN_PROGRESS, WAITING e COMPLETED.
- `createdById`: criador obrigatório.
- `assigneeId`, `teamId`: atribuições opcionais.
- `createdAt`, `updatedAt`: timestamps.

## 3. Histórico

O modelo RequestEvent possui `action`, `payload` JSON opcional, `requestId`, `actorId` opcional e `createdAt`. A criação atual grava `REQUEST_CREATED` dentro da mesma transação que persiste a solicitação.

Ainda é necessário definir quais mudanças geram eventos, o formato dos payloads por tipo de evento, política de retenção e quais eventos podem ser exibidos aos usuários.

## 4. Lacunas para o domínio esperado

| Lacuna | Por que importa | Estado |
|---|---|---|
| Tenant | Multi-tenancy compartilhado aprovado na ADR-015; entidade e isolamento ainda não implementados | Aprovado; implementação pendente |
| AiSuggestion | Necessário para persistir análise, versão, estado de revisão e feedback de IA | Não implementado |
| Relação usuário/equipe | O vínculo do usuário com a empresa será direto por tenantId; elegibilidade/membership de equipe ainda precisa de regra própria | Pendente |
| Política de comentários | Modelo existe, mas regras de edição/exclusão/visibilidade e endpoints não estão definidos por completo | Pendente |
| Eventos de alteração | O schema suporta eventos, mas só a criação foi localizada no fluxo atual | Parcial |
| Retenção/exclusão | Não há política técnica completa registrada no schema | Pendente |

## 5. Regras de integridade

- Persistência transacional para mudanças de solicitação e evento correspondente.
- Identidade autenticada é a origem do criador/ator; não confiar em IDs de usuário enviados pelo cliente.
- IDs de empresa/equipe e relações de atribuição devem ser validados no servidor quando as regras forem aprovadas.
- Redis/BullMQ não é fonte de verdade para entidades do domínio.
- Alterações de schema devem ter migration versionada e revisão de impacto.

## 6. Modelo organizacional aprovado (alvo; ainda não implementado)

A decisão aprovada está registrada na [ADR-015](decisoes-tecnicas.md#adr-015--multi-tenancy-compartilhado). A estrutura-alvo inclui. A separação de identidade aprovada é: User.id como identificador interno e User.keycloakSub como sub externo do Keycloak, único globalmente. Como o schema atual usa User.id como sub, a migração deverá criar keycloakSub, atribuir novos IDs internos e atualizar todas as FKs que referenciam User.id de forma transacional e verificável.

| Entidade | Campos/regras organizacionais |
|---|---|
| Tenant | id imutável, slug globalmente exclusivo, status ACTIVE/SUSPENDED, timestamps |
| User | tenantId obrigatório; identidade externa sub do Keycloak; e-mail globalmente único |
| Team | tenantId obrigatório |
| Request | tenantId obrigatório |
| Comment | tenantId obrigatório |
| RequestEvent | tenantId obrigatório |

As relações devem usar chaves estrangeiras compostas para garantir que criador, responsável, equipe, comentário, evento e solicitação pertençam ao mesmo tenant. Para isso, as tabelas referenciadas precisarão de chaves/índices únicos compatíveis, como (id, tenantId).

A migração deve criar um tenant inicial e preencher tenantId dos registros existentes antes de aplicar NOT NULL e constraints compostas. Não assumir que banco de desenvolvimento não contém dados; verificar estado real e backup antes de executar.

**Pontos de modelagem ainda não aprovados:** unicidade de nome de equipe por tenant; desenho final de User.id versus User.keycloakSub; índices compostos adicionais; estratégia de exclusão/retenção de registros. Não implementar esses detalhes por inferência.

## 7. Divergências entre Prisma e migration identificadas na revisão

No snapshot inspecionado:
- Request.assigneeId e Request.teamId são opcionais no Prisma, mas NOT NULL na migration inicial.
- Request.dueDate é DATE no Prisma, mas TIMESTAMPTZ(3) na migration inicial.
- Team.name possui unicidade global no Prisma/migration atual; o escopo dessa unicidade após multi-tenancy ainda precisa ser decidido.

Essas divergências precisam ser investigadas contra o histórico completo de migrations e o banco efetivamente utilizado antes de preparar a migration multi-tenant. Não corrigir silenciosamente junto com a nova arquitetura.

## 8. Próxima revisão

A entidade Tenant e o isolamento multi-tenant estão aprovados na ADR-015 e devem ser implementados conforme o modelo-alvo da seção 6. Relações adicionais de usuário/equipe e entidades de IA continuam dependentes das regras e contratos correspondentes.
