# Documentação oficial do Revez

**Ponto de entrada:** este documento.  
**Escopo:** produto, regras, arquitetura, contratos, implementação, qualidade e operação.  
**Princípio:** requisitos aprovados descrevem o esperado; código descreve o implementado; testes e evidências demonstram o validado.

## 1. Visão geral

O Revez organiza solicitações de trabalho entre pessoas e equipes. O sistema prevê Web e Mobile conectados à mesma API, PostgreSQL como fonte de verdade, processamento assíncrono com Redis/BullMQ e assistência de IA com revisão humana.

A IA é assistiva: não decide nem altera campos operacionais sem confirmação humana. A documentação distingue o estado atual do repositório das capacidades planejadas.

## 2. Como navegar

### Comece por aqui
1. [Escopo do sistema](00-contexto/escopo-do-sistema.md) — fronteiras e componentes.
2. [Glossário](00-contexto/glossario.md) — termos oficiais.
3. [Visão e escopo do produto](01-produto/visao-e-escopo.md) — problema, público e MVP.
4. [Requisitos](01-produto/requisitos.md) — capacidades e critérios.
5. [Regras de negócio](01-produto/regras-de-negocio.md) — papéis, permissões e regras canônicas.
6. [Fluxos de usuário](01-produto/fluxos-de-usuario.md) — jornadas.
7. [Máquina de estados](01-produto/maquina-de-estados.md) — ciclo de vida da solicitação.
8. [Especificação de telas](01-produto/especificacao-de-telas.md) e [Design Figma](01-produto/design-no-figma.md) — comportamento e referência visual.
9. [Design System](06-design-system/design-system.md) — tokens, componentes, estados e acessibilidade.

### Arquitetura e contratos
- [Arquitetura e diagramas](02-arquitetura/arquitetura-e-diagramas.md) — visão C4 simplificada, componentes e comunicação.
- [Decisões técnicas](02-arquitetura/decisoes-tecnicas.md) — justificativas, trade-offs e ADRs.
- [Segurança e autorização](02-arquitetura/seguranca-e-autorizacao.md) — identidade, papéis, escopo e proteção de dados.
- [Contratos da API](02-arquitetura/contratos-api.md) — endpoints encontrados e contratos necessários.
- [Modelo de dados](02-arquitetura/modelo-de-dados.md) — visão das entidades e lacunas.
- [Dicionário de dados](02-arquitetura/dicionario-de-dados.md) — campos, tipos e significado.
- [Catálogo de eventos](02-arquitetura/catalogo-de-eventos.md) — eventos implementados e candidatos.
- [IA e processamento assíncrono](02-arquitetura/ia-e-processamento-assincrono.md) — revisão de rascunho, jobs, worker, idempotência e revisão humana.

### Entrega e progresso
- [Plano e backlog](03-entrega/plano-e-backlog.md) — épicos e histórias.
- [Decomposição do backlog](03-entrega/decomposicao-do-backlog.md) — tarefas menores e portões de avanço.
- [Matriz de rastreabilidade](03-entrega/matriz-rastreabilidade.md) — requisitos, histórias, código e evidências.
- [Status real da implementação](03-entrega/status-implementacao.md) — fotografia do código inspecionado e lacunas.
- [Guia de implementação](03-entrega/guia-de-implementacao.md) — metodologia de execução e aprendizagem.

### Qualidade, operação e governança
- [Qualidade e aceite](04-qualidade/qualidade-e-aceite.md) — definição de pronto e evidências.
- [Plano de testes](04-qualidade/plano-de-testes.md) — cenários por camada.
- [Ambiente local](05-operacao/ambiente-local.md) — serviços e configuração atuais.
- [Runbook local](05-operacao/runbook-local.md) — procedimentos de desenvolvimento e diagnóstico.
- [Ambientes e deploy](05-operacao/ambientes-e-deploy.md) — requisitos de staging/produção ainda não definidos.
- [Guia de documentação](05-governanca/guia-de-documentacao.md) — governança e manutenção.
- [Revisão técnica e documental](05-governanca/revisao-tecnica-e-documental.md) — achados, riscos e plano de correção.

## 3. Ordem obrigatória antes de implementar

Para qualquer história:
1. Ler o [status real](03-entrega/status-implementacao.md) e reinspecionar branch/commit atual.
2. Ler o requisito, [regra de negócio](01-produto/regras-de-negocio.md), fluxo e tela afetados.
3. Verificar contratos, arquitetura, modelo de dados e decisões existentes.
4. Identificar dependências no backlog e na matriz de rastreabilidade.
5. Definir tarefas, critérios de aceite e testes antes de codificar.
6. Pedir aprovação quando houver mudança de regra de negócio ou decisão arquitetural relevante.
7. Após implementação, executar validações, atualizar status e documentação afetada.

## 4. Estados oficiais

| Estado | Significado |
|---|---|
| Aprovado | Decisão aceita pelo responsável pelo produto |
| Proposto | Recomendação ainda não aprovada |
| Pendente | Falta decisão ou informação |
| Planejado | Está no escopo, sem implementação comprovada |
| Em andamento | Trabalho iniciado |
| Implementado | Código localizado e inspecionado |
| Validado | Critérios executados com evidência |
| Bloqueado | Depende de resolução anterior |
| Fora do MVP | Reservado para fase posterior |

“Implementado” não significa “validado”. A existência de documentação, arquivos, dependências ou componentes não comprova funcionamento.

## 5. Divergências que bloqueiam implementação

- **D-01 — multi-tenancy:** decisões foram aprovadas e registradas na ADR-015; a implementação ainda não existe no schema/API. A migração e o isolamento são bloqueadores técnicos antes de habilitar múltiplas empresas.
- **D-02 — ciclo de solicitação:** criação e listagem existem; detalhe, comentários, transições, atualização e atribuição ainda precisam ser implementados e validados.
- **D-03 — configuração de identidade:** API valida JWT e grupo; configuração real de realm, audience, claims e integração Mobile ainda precisa de validação.
- **D-04 — execução local:** Compose atual inicia dependências, mas não Web/API/Worker; Worker ainda é placeholder.
- **D-05 — IA:** Ollama está no Compose, mas modelo, adaptador, persistência de sugestão, processamento e revisão humana ainda não existem no código inspecionado.

Não contornar essas divergências no código. Consultar a [revisão técnica e documental](05-governanca/revisao-tecnica-e-documental.md) e registrar evidências de correção.

## 6. Fonte de verdade

- Produto: requisitos e regras aprovadas.
- Arquitetura: diagramas e decisões técnicas aprovadas.
- Contratos: OpenAPI e schemas versionados; enquanto OpenAPI não existir, contratos atuais são descritos no documento de API e no código.
- Estado implementado: código da branch/commit inspecionado.
- Estado validado: testes e evidências registrados no status/relatório da entrega.
- Planejamento: backlog, sem ser prova de implementação.

GitHub é a referência oficial do código. A branch de documentação atual é uma proposta de organização e deve passar por revisão/PR antes de integrar à branch principal.

## 7. Manutenção

Manter um documento principal por assunto, usar IDs estáveis, revisar links e atualizar a documentação na mesma entrega que alterar comportamento, arquitetura, contrato ou operação. Ver [guia de documentação](05-governanca/guia-de-documentacao.md).
