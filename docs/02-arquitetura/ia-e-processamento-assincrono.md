# Arquitetura de IA e processamento assíncrono

**Estado:** direção técnica definida para o MVP; contratos de job, modelo, políticas de retentativa e persistência de sugestões ainda precisam ser detalhados.  
**Componentes previstos:** API, PostgreSQL, Redis/BullMQ, Worker e Ollama local.

## 1. Problema que a arquitetura resolve

A inferência de IA pode levar mais tempo ou falhar independentemente da operação de criação da solicitação. Executá-la dentro da mesma requisição HTTP aumenta latência e acopla a disponibilidade do produto a um serviço probabilístico.

A fila separa a operação transacional da análise demorada. A solicitação é persistida primeiro; o trabalho de IA pode ser executado, repetido ou falhar sem desfazer a criação.

## 2. Dois fluxos distintos

### A. Revisão opcional do rascunho

1. Solicitante preenche título e descrição no cliente.
2. Aciona explicitamente “Revisar com IA”.
3. Cliente envia conteúdo minimizado para endpoint de revisão.
4. Serviço de IA produz resposta estruturada.
5. API valida a saída e retorna apontamentos, perguntas e propostas de texto.
6. Cliente apresenta as sugestões; o Solicitante decide individualmente se aplica cada proposta.
7. O rascunho não é criado nem persistido pela revisão.

O comportamento de falha deve preservar o texto e permitir envio normal. A revisão prévia não deve criar job persistente de triagem nem uma solicitação fantasma.

### B. Triagem assíncrona após a criação

1. API valida a solicitação.
2. API persiste solicitação e evento inicial em transação.
3. Após a confirmação da persistência, API publica o trabalho de triagem.
4. API responde ao cliente sem aguardar inferência.
5. Worker consome o job e carrega os dados permitidos da solicitação.
6. Worker sanitiza/minimiza conteúdo e chama o adaptador Ollama.
7. Saída é validada contra schema.
8. Resultado e estado de processamento são persistidos.
9. Operador consulta e revisa a sugestão.
10. Aceitar, editar ou rejeitar gera uma decisão humana rastreável.

O comportamento de falha entre commit no banco e publicação no Redis precisa ser tratado na implementação. Não afirmar entrega garantida até que o mecanismo de publicação e recuperação esteja implementado e testado.

## 3. Responsabilidades

| Componente | Responsabilidade | Não deve fazer |
|---|---|---|
| API | Autenticar, autorizar, validar, persistir e expor estado/resultado | Esperar inferência longa na criação |
| PostgreSQL | Fonte de verdade de solicitações, sugestões e decisões humanas | Ser substituído pelo estado da fila |
| Redis/BullMQ | Transporte, agendamento, tentativas e estado operacional do job | Ser fonte de verdade do resultado de negócio |
| Worker | Consumir jobs, preparar contexto permitido, chamar IA e persistir resultado | Aplicar decisão operacional sem confirmação |
| Adaptador de IA | Isolar protocolo do provedor e validar configuração | Espalhar SDK/modelo pelos módulos |
| Web/Mobile | Mostrar estado e permitir revisão explícita | Confiar em sugestão como regra de negócio |

## 4. Contrato conceitual do job

O payload deve ser mínimo e preferencialmente referenciar a solicitação por ID, evitando duplicar descrição no Redis. O Worker busca dados autorizados no PostgreSQL.

Campos conceituais:
- identificador da solicitação;
- identificador/versionamento do tipo de análise;
- chave de idempotência ou identificador estável do trabalho;
- metadados mínimos de rastreamento.

A forma exata e a estratégia de geração da chave precisam ser definidas na implementação. Nunca colocar access token ou credenciais no job.

## 5. Estados conceituais da análise

| Estado | Significado |
|---|---|
| PENDING | Solicitação de análise registrada e aguardando execução |
| PROCESSING | Worker iniciou o processamento |
| COMPLETED | Resultado válido persistido |
| FAILED | Tentativas esgotadas ou falha não recuperável |
| REVIEWED | Operador registrou decisão humana |

A lista é proposta para a entidade de IA; não existe ainda enum/modelo correspondente no schema atual. Definir se REVIEWED é estado da sugestão ou se revisão deve ser representada em entidade separada antes da migration.

## 6. Idempotência, repetição e falha

Idempotência protege contra efeitos duplicados quando um job é entregue novamente, o Worker cai depois de persistir e antes de confirmar, ou uma retentativa acontece.

A implementação deverá:
- identificar a mesma análise lógica por chave estável;
- impor unicidade no banco para impedir duplicação de resultado equivalente;
- fazer gravação de resultado e evento em transação;
- não sobrescrever decisão humana em reprocessamento;
- limitar tentativas e classificar falhas recuperáveis/não recuperáveis;
- tornar possível inspecionar falhas sem expor conteúdo sensível;
- permitir reprocessamento explícito e seguro.

A política de backoff, timeout, quantidade de tentativas e retenção de jobs ainda precisa de valores aprovados; não inventar limites no código sem registrar a decisão.

## 7. Publicação após transação

Há uma janela de falha entre persistir a solicitação e publicar o job no Redis. A solução mínima deve garantir que uma solicitação não fique silenciosamente sem triagem.

Alternativas a avaliar:
- publicar após commit e registrar estado pendente para recuperação por rotina simples;
- usar tabela de outbox transacional e um publicador;
- outro mecanismo que prove entrega e recuperação.

Não introduzir outbox ou scheduler sem demonstrar a necessidade no contexto da primeira versão. A decisão deve considerar simplicidade, consistência e evidência de recuperação.

## 8. Contrato de saída da IA

A saída deve conter campos estruturados e validados, no mínimo:
- resumo proposto;
- categoria sugerida;
- prioridade sugerida;
- equipe sugerida quando houver equipes elegíveis;
- explicação curta/justificativa para revisão, sem alegar certeza;
- versão do modelo/prompt e metadados necessários para avaliação.

A estrutura exata, enum de confiança e explicações permitidas precisam ser definidas. Não aceitar valores fora dos enums de domínio.

## 9. Revisão humana

O Operador deve conseguir:
- visualizar o resultado e seu estado;
- aceitar uma proposta;
- editar antes de aplicar;
- rejeitar;
- consultar o resultado da decisão depois.

A aplicação de qualquer sugestão deve passar pela mesma validação e autorização de uma atualização manual. O registro de feedback não pode transformar automaticamente a sugestão em dado operacional.

## 10. Privacidade e avaliação

- Entrada limitada a título e descrição, sanitizados.
- Sem anexos, dados financeiros ou de saúde.
- Remover contatos e credenciais reconhecíveis.
- Dataset de avaliação fictício ou anonimizado e versionado.
- Medir qualidade de resumo/classificação e taxa de aceitação/edição/rejeição.
- Comparar prompt/modelo antes de substituir configuração.
- Não afirmar qualidade sem resultado medido.
- Modelo Ollama específico e licença continuam pendentes.

## 11. Fora do MVP

- RAG sobre histórico de solicitações.
- Agentes autônomos que executam ações.
- Treinamento/fine-tuning.
- Escala horizontal e múltiplos workers distribuídos como requisito inicial.
- Plataforma de mensageria separada do Redis/BullMQ.
