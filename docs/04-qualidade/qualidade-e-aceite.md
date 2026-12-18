# Qualidade e critérios de aceite

**Status:** estratégia inicial proposta; ferramentas escolhidas como direção técnica.

## Definição de pronto

- Atende critérios de aceite do requisito e regras de autorização no servidor.
- Comunica estados de carregamento, vazio, sucesso, erro e job pendente quando aplicável.
- Inclui testes proporcionais ao risco e atualiza contrato/diagramas afetados.
- Não expõe segredos nem envia dados desnecessários a serviços externos.
- As interfaces essenciais foram verificadas em tamanhos de tela adequados e com acessibilidade básica.
- Jobs não duplicam efeitos quando repetidos e falhas são observáveis.
- Logs e traces são correlacionáveis e minimizados; métricas técnicas não usam identificadores de alta cardinalidade.

## Estratégia de testes

| Camada | Cobertura proposta | Ferramenta |
|---|---|---|
| Unitário API/worker | Casos de uso, regras, validações e idempotência | Vitest |
| Integração API | Endpoints, PostgreSQL e persistência/eventos | Vitest + Supertest |
| Componentes web | Estados e interações principais | React Testing Library + Vitest |
| Mobile | Componentes e navegação essencial | React Native Testing Library + Jest Expo |
| Ponta a ponta web | Criar e acompanhar solicitação, revisar sugestão | Playwright |
| IA | Schema, exemplos de referência e regressão entre versões | Harness versionado do projeto; ferramenta a decidir |
| Manual | Acessibilidade, emuladores, rede lenta e recuperação | Dispositivos/emuladores a definir |

## Qualidade e avaliação de IA

- Validar toda resposta do modelo contra schema esperado; resposta inválida vira falha controlada.
- Criar conjunto versionado de exemplos fictícios com rótulos de referência para resumo/classificação.
- Acompanhar indicadores adequados ao recurso, como correspondência de categoria e taxa de sugestões aceitas/editadas/rejeitadas; definir limites somente após estabelecer baseline.
- Comparar mudanças de prompt/modelo no conjunto de referência antes de disponibilizar.
- Registrar versão do modelo/configuração, tempo, estado e feedback humano; evitar logar texto sensível integralmente.
- Antes do envio ao provedor, remover contatos e credenciais reconhecíveis e excluir dados financeiros, de saúde e anexos.
- Monitorar timeout, indisponibilidade e retentativas; nunca deixar a falha da IA impedir a operação transacional.
- Não alegar precisão, economia de tempo ou qualidade sem medição e contexto registrados.

## Qualidade de dados

- Definir significado, unidade e período para cada métrica operacional.
- Conferir totais agregados contra registros transacionais de origem.
- Guardar histórico de forma consistente e proteger regras de retenção.
- Usar dados fictícios no desenvolvimento público; remover ou minimizar dados pessoais em qualquer avaliação externa.
- Embeddings, se adotados, devem ser regeneráveis a partir de conteúdo permitido e metadados de versão.

## Observabilidade técnica

- Começar pela API com logs estruturados, identificador de requisição, liveness/readiness e métricas RED (taxa, erros e latência).
- Instrumentar dependências necessárias à prontidão e, quando viável, propagar traces entre API, PostgreSQL, Redis e worker.
- Para o worker, observar duração e resultados dos jobs, retentativas e idade/profundidade das filas, sem expor conteúdo dos jobs.
- Usar OpenTelemetry como proposta de instrumentação e validar a visualização local com Prometheus/Grafana antes de definir a operação de produção.
- Não registrar access tokens, segredos, corpos completos de requisições, descrições de solicitações nem dados pessoais desnecessários.
- Evitar IDs únicos como labels de métricas; manter a cardinalidade controlada.
- Definir objetivos de serviço, retenção e alertas após obter uma linha de base; não escolher limites arbitrários antes disso.

## Checklist de operação local e CI

- Docker Compose inicia PostgreSQL e Redis com health checks e volumes locais adequados.
- Migrations e seed são repetíveis; seed contém dados sintéticos.
- API e worker iniciam com configuração documentada e falham com mensagem clara quando dependências faltam.
- Logs correlacionam solicitação e job com identificador, sem registrar credenciais ou conteúdo sensível desnecessário.
- Quando a fundação de observabilidade for implementada, a stack local deve expor dashboards de métricas e permitir verificar saúde e falhas da API.
- GitHub Actions executa lint, checagem de tipos, testes e builds relevantes.
- `.env.example` documenta nomes de configuração sem valores secretos.

## Critérios de aceite técnicos

1. Criar uma solicitação persiste mesmo com o provedor de IA indisponível.
2. Job enfileirado pode ser processado por worker e consultado por estado.
3. Repetição de job não duplica sugestão ou histórico.
4. Sugestão fica pendente de revisão; aceitar/editar/rejeitar cria registro rastreável.
5. Erros de API, banco, Redis e provedor têm comportamento previsível e logs seguros.
6. O fluxo web essencial e os casos de uso críticos têm testes automatizados.
7. A API rejeita requisições não autenticadas e aplica os limites de acesso de Solicitantes e Operadores, inclusive em filas, detalhes, comentários e atualizações.
8. A fundação de observabilidade permite correlacionar erros da API com métricas e logs sem expor segredos ou conteúdo sensível.

## Processo de validação e evidências

A definição de pronto acima é obrigatória e deve ser aplicada proporcionalmente ao risco e ao tipo de alteração. Código escrito, tela renderizada ou teste isolado aprovado não comprovam, por si só, que uma funcionalidade está concluída.

### Matriz mínima de validação

| Tipo de alteração | Verificações esperadas |
|---|---|
| Regra de domínio ou caso de uso | Testes unitários dos cenários válidos, inválidos e limites; integração com persistência quando aplicável |
| Endpoint/API | Validação de entrada, autenticação, autorização, respostas e erros; testes de integração e contrato/OpenAPI |
| Web | Testes de componentes/interações, estados de carregamento/erro/vazio e E2E para fluxos críticos afetados |
| Mobile | Testes de componentes e navegação; validação em emulador/dispositivo quando o ambiente estiver disponível |
| Banco/migration | Aplicação em banco de teste, integridade, compatibilidade com dados existentes e estratégia de reversão quando aplicável |
| Fila/worker | Testes de sucesso, falha, timeout, retentativa, idempotência e recuperação |
| IA/prompts/modelo | Validação de schema, conjunto de referência versionado, regressão, tratamento de indisponibilidade e revisão humana |
| Configuração/infraestrutura | Inicialização reproduzível, health checks, configuração segura e documentação atualizada |
| Alteração transversal | Lint, formatação, tipos, testes dos componentes afetados e build dos projetos relevantes |

A matriz indica verificações esperadas, não afirma que todas já estão configuradas ou executáveis no repositório. Confirmar os scripts e ferramentas realmente disponíveis antes de reportar resultados.

### Registro obrigatório do resultado

Ao reportar uma etapa, registrar:

- comandos executados e respectivos resultados;
- testes que passaram e falharam;
- verificações não executadas e o motivo;
- limitações de ambiente ou dependências externas;
- riscos ou regressões ainda não resolvidos;
- evidência de atendimento aos critérios de aceite.

Distinguir claramente **não executado**, **falhou**, **bloqueado** e **aprovado**. Não converter ausência de falha observada em aprovação.

### Revisão de segurança e contratos

Em mudanças relevantes, revisar:

- autenticação e autorização aplicadas no servidor, inclusive acesso direto a recursos;
- validação e normalização de dados na fronteira da aplicação;
- exposição de segredos, tokens, dados pessoais e conteúdo enviado ao provedor de IA;
- consistência dos contratos compartilhados e da especificação OpenAPI;
- efeitos duplicados em operações repetíveis e jobs;
- comportamento degradado quando banco, Redis, worker ou provedor de IA estiver indisponível.

### Aceite e documentação

Uma história só pode ser marcada como concluída quando os critérios de aceite forem demonstrados por testes, inspeção ou validação manual documentada. Se alguma validação não for possível, a história deve indicar explicitamente a pendência e não declarar cobertura inexistente.

Atualizar a documentação correspondente quando a implementação alterar comportamento, contrato, arquitetura, operação ou decisão técnica. Não duplicar a especificação: manter cada informação em seu documento de referência e criar links entre eles.

