# Decomposição do backlog em tarefas

**Documento complementar:** [plano e backlog](plano-e-backlog.md) contém épicos, histórias, critérios e estimativas. Este documento quebra as histórias em tarefas executáveis.

**Regra:** tarefas abaixo não alteram regras de negócio. Quando houver dependência de uma decisão pendente, a tarefa fica bloqueada até aprovação.

## 1. Portões de avanço

| Portão | Condição para avançar |
|---|---|
| G0 — Produto | Regras de visibilidade e multi-tenancy aprovadas; campos/transições e configuração real do SSO ainda precisam de validação |
| G1 — Fundação | Workspace, scripts, CI e ambiente local reproduzíveis |
| G2 — API central | Criar/listar/detalhar/comentar/atualizar/atribuir com autorização e testes |
| G3 — Web | Fluxo principal Web integrado à API real |
| G4 — Mobile | Fluxo essencial Mobile integrado aos mesmos contratos |
| G5 — IA | Jobs recuperáveis, resultados revisáveis e falha isolada do fluxo transacional |
| G6 — MVP | Segurança, qualidade, métricas, demonstração e documentação validadas |

Não avançar por calendário. Avançar quando o portão anterior tiver evidência.

## 2. Fase 0 — Decisões e alinhamento de produto

| Tarefa | Descrição | Dependência | Estado |
|---|---|---|---|
| P-01.1 | Confirmar se o produto atende operação interna, atendimento externo ou ambos | Nenhuma | Pendente |
| P-01.2 | Definir o limite organizacional representado pelo termo “empresa” | P-01.1 | Aprovado: multi-tenancy compartilhado (ADR-015) |
| P-01.3 | Definir se usuários podem pertencer a uma ou mais empresas/equipes | P-01.2 | Aprovado: uma empresa por conta; contas separadas por empresa |
| P-01.4 | Aprovar matriz de leitura e ações por papel | P-01.2 | Leitura por empresa aprovada no ADR-013; demais ações específicas continuam pendentes |
| P-01.5 | Definir claims, audience, issuer, grupo e provisionamento Keycloak | Ambiente Keycloak | Parcial: Keycloak/grupo preservados; validar configuração real e provisionador administrativo |
| P-01.6 | Definir edição, exclusão, arquivamento e retenção de solicitações | P-01.4 | Pendente |
| P-01.7 | Consolidar categorias, prioridades, prazo e transições | Regras já registradas | Revisar e confirmar |
| P-01.8 | Confirmar escopo de IA, dados permitidos e política de retenção | P-01.1 | Parcial; modelo e qualidade pendentes |
| P-01.9 | Definir critérios de sucesso e baseline do piloto | Fluxos de produto | Pendente para meta |

**Saída da fase:** requisitos sem contradições, matriz de permissões aprovada, decisões registradas e backlog sem dependências ocultas.

## 3. Fase 1 — Fundação de engenharia

### F-01 — Monorepo e workspaces
- F-01.1 Conferir workspaces e pacotes reconhecidos pelo pnpm.
- F-01.2 Conferir scripts de desenvolvimento por aplicação.
- F-01.3 Documentar limites de dependência entre apps e packages.
- F-01.4 Garantir que contratos compartilhados não importem código de interface.

### F-02 — Qualidade estática
- F-02.1 Conferir lint por pacote.
- F-02.2 Conferir typecheck por pacote.
- F-02.3 Conferir formatação e arquivos ignorados.
- F-02.4 Definir scripts de teste por pacote.
- F-02.5 Validar o comando agregado local e CI.

### F-03 — Ambiente local
- F-03.1 Revisar variáveis e portas do PostgreSQL/Redis.
- F-03.2 Validar health checks e persistência dos volumes.
- F-03.3 Provisionar realm/client/grupos do Keycloak de forma reproduzível.
- F-03.4 Definir modelo Ollama e procedimento de obtenção/licença.
- F-03.5 Definir como iniciar Web e API localmente.
- F-03.6 Incluir Worker no ambiente quando existir processo funcional.
- F-03.7 Documentar endereços de host, container e emulador.

### F-04 — CI
- F-04.1 Conferir gatilhos de pull request e push.
- F-04.2 Conferir instalação com lockfile.
- F-04.3 Executar lint, typecheck, testes e format check.
- F-04.4 Adicionar build quando os pacotes tiverem build verificável.
- F-04.5 Confirmar que falhas interrompem o pipeline.

### F-05 — Banco e seed
- F-05.1 Implementar a ADR-015: Tenant, tenantId, backfill e constraints compostas.
- F-05.2 Revisar schema e relações de domínio.
- F-05.3 Criar migrations pequenas e reversíveis quando possível.
- F-05.4 Definir estratégia de seed idempotente com dados fictícios.
- F-05.5 Validar banco vazio e atualização a partir do schema/migrations atuais.

### F-06 — Observabilidade mínima
- F-06.1 Definir logs estruturados e correlação de requisição.
- F-06.2 Definir health/readiness para API e dependências necessárias.
- F-06.3 Medir latência, volume e erros da API.
- F-06.4 Acrescentar métricas de fila e worker quando existirem.
- F-06.5 Avaliar necessidade real de dashboards/stack local antes de adicionar serviços.

**Saída da fase:** desenvolvimento local reproduzível e pipeline que valida o código existente.

## 4. Fase 2 — API e domínio de solicitações

A API é a fonte das regras de negócio. Os clientes não devem replicar autorização nem transições.

### A-01 — Criar solicitação
- A-01.1 Confirmar contrato de entrada e resposta.
- A-01.2 Confirmar campos obrigatórios e valores válidos.
- A-01.3 Confirmar identidade do criador derivada do token.
- A-01.4 Validar payload na fronteira da API.
- A-01.5 Persistir solicitação e evento inicial em transação.
- A-01.6 Padronizar resposta e erros.
- A-01.7 Testar sucesso, validação, não autenticado e falha de persistência.

**Estado atual:** existe primeira implementação. Fazer revisão de gaps; não duplicar o que já está feito.

### A-02 — Listar solicitações
- A-02.1 Aplicar o tenant autenticado e a regra de leitura aprovada no ADR-013.
- A-02.2 Definir filtros e ordenação.
- A-02.3 Definir paginação e limites.
- A-02.4 Validar query string.
- A-02.5 Aplicar escopo autorizado no servidor e na consulta.
- A-02.6 Testar Solicitante, Operador, isolamento organizacional, filtros e limites.

**Estado atual:** paginação implementada; regra atual de Solicitante é própria solicitação e não há isolamento por tenant, divergindo da regra aprovada.

### A-03 — Consultar detalhes
- A-03.1 Definir DTO de detalhe.
- A-03.2 Definir autorização de leitura.
- A-03.3 Implementar consulta de solicitação.
- A-03.4 Carregar comentários e eventos permitidos.
- A-03.5 Implementar rota e controller.
- A-03.6 Testar sucesso, não encontrado e acesso negado.

### A-04 — Comentários e atualização
- A-04.1 Aprovar regras de comentário e edição.
- A-04.2 Implementar criação de comentário.
- A-04.3 Definir e implementar matriz de transições de estado.
- A-04.4 Validar campos que cada papel pode alterar.
- A-04.5 Persistir alterações e eventos na mesma transação.
- A-04.6 Testar permissões, transições inválidas, conteúdo inválido e falhas.

### A-05 — Atribuição
- A-05.1 Definir elegibilidade de equipe e responsável.
- A-05.2 Validar papel Operador e escopo organizacional.
- A-05.3 Implementar atribuição/reatribuição.
- A-05.4 Registrar evento de atribuição.
- A-05.5 Testar referências inválidas, reatribuição e histórico.

### Contratos e documentação da API
- API-DOC.1 Definir formato de erros e convenções HTTP.
- API-DOC.2 Documentar endpoints efetivamente implementados em OpenAPI.
- API-DOC.3 Definir estratégia de compartilhamento/geração de tipos.
- API-DOC.4 Validar contrato com testes e consumidores Web/Mobile.

**Saída da fase:** API central com fluxo de solicitação coerente, autorização server-side e contrato consumível.

## 5. Fase 3 — Web

### W-01 — Fila
- W-01.1 Definir estrutura visual com base no Figma e regras aprovadas.
- W-01.2 Consumir endpoint de listagem.
- W-01.3 Renderizar dados e paginação.
- W-01.4 Implementar carregamento, vazio, erro e nova tentativa.
- W-01.5 Validar acessibilidade básica e responsividade.

### W-02 — Busca e filtros
- W-02.1 Confirmar filtros suportados pela API.
- W-02.2 Sincronizar filtros com estado/URL quando necessário.
- W-02.3 Implementar combinação e limpeza de filtros.
- W-02.4 Testar parâmetros inválidos e ausência de resultados.

### W-03 — Detalhes
- W-03.1 Criar rota de detalhe.
- W-03.2 Consumir endpoint de detalhe.
- W-03.3 Exibir dados, atribuição, comentários e histórico.
- W-03.4 Tratar carregamento, erro e não encontrado.

### W-04 — Criação
- W-04.1 Revisar formulário existente contra requisito aprovado.
- W-04.2 Aplicar validação e mensagens consistentes.
- W-04.3 Preservar dados em falha recuperável.
- W-04.4 Confirmar criação e atualizar navegação/fila.
- W-04.5 Testar acessibilidade e estados de submissão.

### W-05 — Ações
- W-05.1 Implementar comentário.
- W-05.2 Implementar atualização permitida.
- W-05.3 Implementar atribuição para Operador.
- W-05.4 Atualizar estado da interface a partir da resposta da API.
- W-05.5 Testar erro, autorização e repetição segura.

### W-06 — E2E Web
- W-06.1 Preparar ambiente de teste isolado.
- W-06.2 Cobrir autenticação/entrada de usuário conforme ambiente.
- W-06.3 Cobrir criar, localizar e abrir solicitação.
- W-06.4 Cobrir ação autorizada e ação negada.
- W-06.5 Documentar execução e limitações.

**Saída da fase:** fluxo principal Web concluído sobre API real, não apenas telas estáticas.

## 6. Fase 4 — Mobile

- M-01.1 Configurar Expo e navegação.
- M-01.2 Implementar autenticação Keycloak conforme decisão aprovada.
- M-01.3 Implementar cliente HTTP compartilhando contratos, não componentes visuais.
- M-01.4 Construir fila e estados de carregamento/vazio/erro.
- M-02.1 Implementar detalhe e histórico.
- M-02.2 Preservar contexto de navegação quando viável.
- M-03.1 Implementar formulário e validação.
- M-03.2 Preservar entrada em erro recuperável.
- M-04.1 Implementar comentário e ações permitidas.
- M-04.2 Implementar revisão humana de IA quando disponível.
- M-05.1 Testar componentes e navegação.
- M-05.2 Validar em emulador/dispositivo disponível e documentar limitações.

**Saída da fase:** o mesmo fluxo funcional essencial do Web disponível no Mobile, com autorização aplicada pela API.

## 7. Fase 5 — Worker e IA assistiva

### Revisão opcional do rascunho
- IA-01.1 Definir contrato de entrada/saída estruturada.
- IA-01.2 Definir minimização e sanitização de dados.
- IA-01.3 Criar adaptador do provedor e configurar modelo aprovado.
- IA-01.4 Expor chamada explícita de revisão sem persistir o rascunho.
- IA-01.5 Implementar timeout, erro recuperável e preservação do formulário.
- IA-01.6 Implementar painel com perguntas e propostas aplicáveis individualmente.

### Triagem assíncrona
- IA-02.1 Definir payload mínimo do job.
- IA-02.2 Implementar publicação do job após criação.
- IA-02.3 Implementar Worker e consumo BullMQ.
- IA-02.4 Persistir estado de processamento e resultado estruturado.
- IA-02.5 Implementar idempotência e retentativas limitadas.
- IA-02.6 Tratar falha, timeout, job inválido e reprocessamento.
- IA-02.7 Expor consulta de estado e sugestão.
- IA-02.8 Implementar revisão humana: aceitar, editar ou rejeitar.
- IA-02.9 Registrar versão/configuração e feedback.
- IA-02.10 Garantir que IA nunca atualize campos operacionais sem confirmação.

### Avaliação
- IA-03.1 Criar conjunto fictício/anonimizado de referência.
- IA-03.2 Definir métricas de qualidade para resumo e classificação.
- IA-03.3 Criar execução reproduzível e relatório.
- IA-03.4 Comparar versões antes de alterar prompt/modelo.
- IA-03.5 Registrar limitações e casos inadequados.

**Saída da fase:** IA útil, opcional, observável e revisada por humanos; falhas não bloqueiam o fluxo central.

## 8. Fase 6 — Dados, segurança e demonstração

- D-01.1 Aprovar definições das métricas e períodos.
- D-01.2 Implementar consultas/indicadores coerentes com eventos.
- D-01.3 Validar cálculos contra registros de origem.
- D-02.1 Completar eventos de domínio para alterações relevantes.
- D-02.2 Definir payloads, ator e política de retenção.
- D-03.1 Revisar autorização por papel e empresa em todas as rotas.
- D-03.2 Revisar dados enviados à IA e logs.
- D-03.3 Revisar segredos, CORS, configuração e dependências.
- D-04.1 Documentar instalação, configuração, migrations, seed e execução de cada app.
- D-04.2 Documentar limitações conhecidas.
- D-05.1 Criar cenário fictício reproduzível.
- D-05.2 Demonstrar Web, Mobile, API e Worker integrados.
- D-05.3 Executar checklist de aceite do MVP.

**Saída da fase:** demonstração reproduzível e evidência suficiente para considerar o MVP validado.

## 9. Política de manutenção do backlog

- Manter os IDs de épicos e histórias existentes.
- Criar IDs TASK sob a história correspondente quando a decomposição começar.
- Uma tarefa deve produzir evidência concreta e ter dependência explícita.
- Atualizar estado somente após inspeção/execução.
- Se surgir regra nova, voltar à fase de produto; não escondê-la como detalhe técnico.
- Se uma história ficar grande, dividir por comportamento demonstrável, não apenas por camada.
- Reordenar fases somente quando houver justificativa de dependência ou redução de risco.
