# Glossário do Revez

| Termo | Definição |
|---|---|
| Solicitação | Registro de uma necessidade de trabalho que percorre um ciclo de atendimento |
| Solicitante | Pessoa autenticada que registra solicitações e interage dentro das permissões concedidas |
| Operador | Pessoa autenticada pertencente ao grupo Keycloak configurado para operação |
| Equipe | Agrupamento responsável por tratar solicitações |
| Responsável | Pessoa atualmente atribuída a uma solicitação |
| Fila | Visão paginada das solicitações disponíveis ao usuário conforme autorização |
| Histórico | Linha do tempo de eventos relevantes da solicitação |
| Comentário | Mensagem associada a uma solicitação e atribuída ao autor |
| Sugestão de IA | Resultado probabilístico apresentado para revisão humana |
| Revisão de rascunho | Análise opcional solicitada pelo Solicitante antes de enviar uma solicitação |
| Triagem assistida | Análise assíncrona posterior à criação para sugerir resumo, categoria, prioridade e equipe |
| Job | Unidade de trabalho assíncrono gerenciada por BullMQ |
| Worker | Processo separado que consome jobs e executa trabalho demorado |
| Organização/empresa | Cliente/empresa que utiliza o Revez; representada tecnicamente por um Tenant |
| Tenant | Registro que representa uma empresa no modelo multi-tenant compartilhado; possui id imutável, slug exclusivo e estado ACTIVE/SUSPENDED |
| Evento de domínio | Registro persistente de algo relevante que ocorreu no negócio |
| Evento de infraestrutura | Sinal técnico de execução/observabilidade, não equivalente ao histórico de domínio |
| Idempotência | Propriedade que impede uma repetição de produzir efeitos duplicados |
| OpenAPI | Especificação formal dos contratos HTTP da API |
| SSO | Autenticação centralizada por provedor de identidade, neste projeto Keycloak |

## Convenções de linguagem

- Usar **solicitação** para a entidade principal; evitar alternar com ticket/chamado sem motivo.
- Usar **Solicitante** e **Operador** como nomes dos papéis de produto.
- Usar **sugestão** em vez de decisão/recomendação automática quando se tratar de saída da IA.
- Usar **fila** para a lista de trabalho, não para o mecanismo Redis/BullMQ. Quando necessário, escrever “fila de jobs”.
- Diferenciar **estado da solicitação** de **estado da análise de IA**.
