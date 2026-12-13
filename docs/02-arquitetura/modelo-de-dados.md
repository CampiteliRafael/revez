# Modelo de dados do Revez

> Para a descrição campo a campo, consultar o [dicionário de dados](dicionario-de-dados.md). Este documento resume entidades e lacunas de domínio; o schema Prisma continua sendo a referência do estado implementado.


**Fonte do estado implementado:** `apps/api/prisma/schema.prisma` na branch `main`, commit `669d1c038898939298dadaa6f58325c9ff3d818f`.  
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
| Empresa/tenant | Regras atuais falam em solicitações da empresa, mas o schema não representa a empresa | Pendente de decisão |
| AiSuggestion | Necessário para persistir análise, versão, estado de revisão e feedback de IA | Não implementado |
| Relação de membros/equipes | Necessária para validar se usuário pertence à empresa/equipe e pode ser atribuído | Pendente de definição |
| Política de comentários | Modelo existe, mas regras de edição/exclusão/visibilidade e endpoints não estão definidos por completo | Pendente |
| Eventos de alteração | O schema suporta eventos, mas só a criação foi localizada no fluxo atual | Parcial |
| Retenção/exclusão | Não há política técnica completa registrada no schema | Pendente |

## 5. Regras de integridade

- Persistência transacional para mudanças de solicitação e evento correspondente.
- Identidade autenticada é a origem do criador/ator; não confiar em IDs de usuário enviados pelo cliente.
- IDs de empresa/equipe e relações de atribuição devem ser validados no servidor quando as regras forem aprovadas.
- Redis/BullMQ não é fonte de verdade para entidades do domínio.
- Alterações de schema devem ter migration versionada e revisão de impacto.

## 6. Próxima revisão

Antes de adicionar tabelas para empresa, membros ou IA, resolver as regras correspondentes em requisitos e ADR. Evitar antecipar modelagem de multi-tenancy sem definição aprovada do limite organizacional.
