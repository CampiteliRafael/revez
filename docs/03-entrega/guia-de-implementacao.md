# Guia de implementação do Revez

Este documento é o procedimento operacional para transformar requisitos aprovados em software validado. Ele complementa o backlog: não substitui requisitos, decisões arquiteturais nem critérios de aceite.

## 1. Unidade de trabalho

A unidade de planejamento é a **história vertical**: uma capacidade percebida pelo usuário ou consumidor que atravessa as camadas necessárias. Cada história deve ser dividida em tarefas técnicas pequenas, ordenadas por dependência.

Uma história não deve ser considerada pequena apenas por ter poucas linhas de código. Ela precisa ter:
- resultado observável;
- escopo limitado;
- dependências conhecidas;
- critério de aceite verificável;
- risco que possa ser avaliado;
- caminho de validação.

## 2. Ciclo obrigatório de implementação

### Etapa 0 — Sincronizar o contexto
1. Consultar branch, commit e estado de trabalho.
2. Ler o status de implementação.
3. Ler requisito, fluxo, arquitetura, decisão e critério de aceite relacionados.
4. Inspecionar os arquivos que serão alterados e seus consumidores.
5. Identificar alterações existentes que não podem ser sobrescritas.

**Saída:** diagnóstico do estado atual e lista do que falta.

### Etapa 1 — Entender o problema
Responder antes de codificar:
- Qual problema de produto ou técnico está sendo resolvido?
- Quem é afetado e em qual fluxo?
- O que acontece hoje?
- Qual é o comportamento esperado?
- Como saberemos que o problema foi resolvido?

**Saída:** descrição curta do problema e do resultado esperado.

### Etapa 2 — Planejar a menor solução
1. Dividir a história em tarefas independentes sempre que possível.
2. Definir ordem por dependências reais.
3. Identificar contratos entre Web, Mobile, API, Worker e banco.
4. Identificar riscos de autenticação, autorização, privacidade e integridade.
5. Reutilizar a stack existente antes de propor dependências.
6. Apresentar alternativas e trade-offs quando a decisão for relevante.
7. Pedir aprovação antes de alterar regra de negócio ou decisão arquitetural aprovada.

**Saída:** plano curto, com arquivos/componentes prováveis, testes e pontos de aprovação.

### Etapa 3 — Implementar em fatias
Ordem preferencial quando a história atravessa o sistema:
1. Regra de domínio e contrato.
2. Persistência e migration, se necessária.
3. Caso de uso e autorização na API.
4. Testes de unidade e integração da API.
5. Cliente Web.
6. Cliente Mobile, quando fizer parte da história.
7. Worker e eventos assíncronos, quando fizer parte da história.
8. Documentação e observabilidade necessárias.

A ordem pode mudar se a dependência concreta exigir, mas a regra de negócio deve ter uma fonte única e não pode ser duplicada nos clientes.

### Etapa 4 — Validar
Executar somente verificações que façam sentido para a mudança, mas nunca omitir a validação necessária:
- testes unitários do domínio/use case;
- testes de API e persistência;
- testes de contrato entre consumidores e API;
- testes E2E dos fluxos críticos;
- lint, typecheck, formatação e build;
- revisão de autorização, validação de entrada, exposição de dados e falhas;
- migrations aplicadas em banco vazio e atualização de banco existente, quando aplicável.

Registrar comandos e resultados. Se não for possível executar, informar o motivo e deixar a validação pendente.

### Etapa 5 — Concluir e atualizar
Uma história pode ser marcada como validada somente quando:
- todos os critérios de aceite têm evidência;
- testes relevantes passaram;
- riscos de segurança foram revisados;
- documentação afetada foi atualizada;
- status de implementação reflete o código real;
- limitações conhecidas foram registradas.

O resumo da entrega deve informar: o que foi feito, problema resolvido, como funciona, por que a abordagem foi escolhida, arquivos alterados, testes executados, resultados, limitações e próxima etapa.

## 3. Decomposição em tarefas

Uma tarefa técnica deve caber em um ciclo curto de implementação e revisão. Se envolver muitas camadas, múltiplos comportamentos ou decisões independentes, dividir.

Modelo recomendado:

| Ordem | Tarefa | Camada | Dependência | Evidência de conclusão |
|---|---|---|---|---|
| 1 | Confirmar regra e contrato | Produto/contratos | Decisão aprovada | Requisito atualizado |
| 2 | Implementar regra isolada | Domínio/API | 1 | Teste unitário |
| 3 | Persistir dados | Dados | 1 | Migration e teste |
| 4 | Expor comportamento | API | 2 e 3 | Teste HTTP |
| 5 | Consumir no cliente | Web/Mobile | 4 | Teste de componente/fluxo |
| 6 | Validar integração | Sistema | 2–5 | Evidência E2E |
| 7 | Atualizar documentação | Docs | 1–6 | Links e status revisados |

Nem toda história precisa de todas as tarefas. Não criar camada, teste ou serviço sem necessidade real.

## 4. Primeira decomposição recomendada: fechar o fluxo de solicitações na API

Esta decomposição é uma proposta de execução, não autorização para mudar regras ainda pendentes.

### A-01 — Criar solicitação
- Confirmar contrato final de entrada e resposta.
- Confirmar campos obrigatórios, identidade do criador e estado inicial.
- Confirmar comportamento de equipe/responsável na criação.
- Validar payload na fronteira da API.
- Executar caso de uso e persistir solicitação.
- Registrar evento de criação na mesma transação.
- Testar sucesso, payload inválido, usuário não autenticado e falha de persistência.
- Validar migration/schema e contrato compartilhado.

**Estado atual:** primeira versão já existe. Não reimplementar; revisar gaps e testes antes de expandir.

### A-02 — Listar solicitações
- Resolver a regra D-01 de visibilidade e escopo da empresa.
- Definir filtros, ordenação padrão, tamanho máximo de página e comportamento sem resultados.
- Validar query string e limites.
- Aplicar autorização no caso de uso/repositório.
- Expor resposta paginada e erros consistentes.
- Testar Solicitante, Operador, isolamento entre empresas, filtros e limites.

**Estado atual:** paginação e filtro por criador existem; regra da empresa não está representada e a visibilidade documentada diverge do código.

### A-03 — Consultar detalhes
- Definir campos retornados e dados relacionados.
- Definir autorização de leitura conforme D-01.
- Criar caso de uso de consulta.
- Criar rota/controller.
- Incluir comentários e histórico quando as regras correspondentes estiverem definidas.
- Testar inexistente, acesso permitido/negado e dados relacionados.

**Estado atual:** não encontrada implementação.

### A-04 — Comentar e atualizar
- Confirmar quais campos cada papel pode alterar.
- Formalizar matriz de transições e impedir estados inválidos.
- Definir regras de comentário, edição e retenção.
- Implementar casos de uso separados se tiverem regras distintas.
- Persistir atualização e evento de domínio na mesma transação.
- Testar permissões, transições, conteúdo inválido e falhas transacionais.

**Estado atual:** não encontrada implementação de endpoints/casos de uso.

### A-05 — Atribuir equipe e responsável
- Confirmar se atribuição é uma operação única ou duas ações.
- Definir elegibilidade de equipes e responsáveis.
- Validar autorização de Operador.
- Persistir alteração e evento de histórico.
- Testar referências inexistentes, acesso, reatribuição e histórico.

**Estado atual:** relações no schema existem; fluxo não encontrado.

## 5. Critérios para decisões técnicas

Antes de introduzir uma tecnologia ou abstração, registrar:
1. Problema concreto.
2. Consequência de não resolver.
3. Solução mais simples disponível na stack atual.
4. Alternativas relevantes.
5. Custos operacionais e de manutenção.
6. Impactos de segurança e teste.
7. Evidência que permitirá validar a escolha.

Não usar complexidade de escala hipotética como justificativa para a primeira versão.

## 6. Aprendizagem integrada

Para cada implementação relevante, explicar:
- o conceito técnico;
- o problema que ele resolve no Revez;
- onde aparece no código;
- como o fluxo funciona;
- por que a abordagem foi escolhida;
- em quais condições ela deixaria de ser adequada.

A aprendizagem deve acompanhar a entrega. Não criar tarefas teóricas sem relação com uma necessidade real do produto.
