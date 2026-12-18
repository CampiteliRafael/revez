# Catálogo de eventos de domínio

**Estado:** evento de criação implementado; demais eventos são necessários ou candidatos e não devem ser considerados existentes.

## 1. Propósito

Eventos de domínio preservam a trilha de alterações relevantes de uma solicitação e apoiam auditoria, histórico visível e métricas. Eles não são logs técnicos e não são mensagens de fila.

O modelo atual `RequestEvent` possui ação, payload JSON opcional, referência à solicitação, ator opcional e instante.

## 2. Evento implementado

| Ação | Quando ocorre | Ator | Estado |
|---|---|---|---|
| `REQUEST_CREATED` | Solicitação criada com sucesso | Criador autenticado | Implementado; gravado na mesma transação da criação |

## 3. Eventos candidatos para o ciclo de vida

| Ação candidata | Quando deve ocorrer | Dados mínimos candidatos | Estado |
|---|---|---|---|
| `REQUEST_STATUS_CHANGED` | Estado alterado | estado anterior e novo | Pendente |
| `REQUEST_PRIORITY_CHANGED` | Prioridade alterada | valor anterior e novo | Pendente |
| `REQUEST_CATEGORY_CHANGED` | Categoria alterada | valor anterior e novo | Pendente |
| `REQUEST_DUE_DATE_CHANGED` | Prazo alterado | data anterior e nova | Pendente |
| `REQUEST_TEAM_ASSIGNED` | Equipe atribuída/alterada/removida | equipe anterior e nova | Pendente |
| `REQUEST_ASSIGNEE_CHANGED` | Responsável atribuído/alterado/removido | responsável anterior e novo | Pendente |
| `COMMENT_CREATED` | Comentário criado | identificador do comentário | Pendente |
| `AI_ANALYSIS_REQUESTED` | Análise de IA registrada | tipo e versão da análise | Pendente |
| `AI_SUGGESTION_COMPLETED` | Resultado de IA persistido | identificador da sugestão e versão | Pendente |
| `AI_SUGGESTION_REVIEWED` | Operador aceitou/editou/rejeitou | identificador, decisão e campos aplicados | Pendente |

Os nomes são propostas de convenção. Consolidar antes de implementar para evitar eventos duplicados ou incompatíveis.

## 4. Regras de gravação

- Evento e alteração de domínio devem ser persistidos na mesma transação quando representam a mesma operação.
- Ator deve ser derivado da identidade autenticada; ator nulo só é permitido para processos de sistema explicitamente identificados.
- Payload deve guardar apenas dados necessários para explicar a mudança.
- Não registrar descrição completa, tokens, credenciais ou dados sensíveis no payload.
- Evento é append-only no fluxo normal; correções devem ser representadas por novos eventos, não por edição silenciosa.
- Definir se comentários são eventos separados e se são exibidos no mesmo histórico.
- Definir política de retenção e exportação antes de prometer auditoria regulatória.

## 5. Evento de domínio versus job

| Evento de domínio | Job de fila |
|---|---|
| Registra algo que aconteceu no negócio | Solicita trabalho que ainda precisa ser executado |
| Persistido no PostgreSQL | Transportado/gerenciado por BullMQ/Redis |
| Histórico e métricas | Execução, retentativa e falha operacional |
| Não deve ser apagado ao limpar fila | Pode expirar conforme política operacional |

Um job concluído não substitui o evento de que uma sugestão foi produzida; um evento de domínio não substitui o mecanismo de entrega do job.
