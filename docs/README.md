# Documentação oficial do Revez

**Papel deste documento:** índice central e guia de navegação do projeto.  
**Fonte de verdade:** documentação aprovada em `docs/` + código efetivamente versionado.  
**Estado da documentação:** reorganização inicial; revisar os itens pendentes antes de iniciar novos épicos.

## 1. O que é o Revez

O Revez é uma plataforma para organizar solicitações de trabalho entre pessoas e equipes, desde a criação até o acompanhamento e a conclusão. O produto prevê clientes Web e Mobile conectados à mesma API, persistência centralizada, processamento assíncrono e recursos de IA assistiva. A IA deve apoiar a preparação e a triagem, sem tomar decisões operacionais no lugar das pessoas.

## 2. Como usar esta documentação

Este repositório separa cinco tipos de informação que não devem ser confundidos:

1. **O que o produto deve ser:** visão, escopo, requisitos, regras e fluxos.
2. **Como o sistema foi projetado:** arquitetura, dados, integrações e decisões técnicas.
3. **Como será construído:** fases, épicos, histórias, tarefas e dependências.
4. **O que realmente existe:** status de implementação sustentado por evidências no código.
5. **Como provar que funciona:** estratégia de testes, segurança, critérios de aceite e validação.

Quando houver divergência, não assuma que o documento mais recente ou o código está automaticamente correto. Registre a divergência, identifique se é requisito, decisão ou implementação, e resolva antes de alterar comportamento de negócio.

## 3. Mapa da documentação

### Contexto e produto
- [Escopo do sistema](00-contexto/escopo-do-sistema.md) — aplicações, serviços, responsabilidades e limites do sistema.
- [Visão e escopo do produto](01-produto/visao-e-escopo.md) — problema, público, proposta de valor e limites do MVP.
- [Requisitos](01-produto/requisitos.md) — requisitos funcionais/não funcionais, regras e critérios.
- [Fluxos de usuário](01-produto/fluxos-de-usuario.md) — jornadas e comportamentos esperados.
- [Design no Figma](01-produto/design-no-figma.md) — referência visual e pendências de UX.

### Arquitetura
- [Arquitetura e diagramas](02-arquitetura/arquitetura-e-diagramas.md) — contexto, componentes, fluxos e responsabilidades.
- [Modelo de dados](02-arquitetura/modelo-de-dados.md) — entidades atuais, relações e lacunas.
- [Decisões técnicas](02-arquitetura/decisoes-tecnicas.md) — escolhas, justificativas, alternativas e consequências.

### Entrega e implementação
- [Plano e backlog](03-entrega/plano-e-backlog.md) — épicos, histórias, dependências e sequência.
- [Decomposição do backlog](03-entrega/decomposicao-do-backlog.md) — tarefas menores por fase e portões de avanço.
- [Status real da implementação](03-entrega/status-implementacao.md) — o que foi verificado no código, o que falta e divergências.
- [Guia de implementação](03-entrega/guia-de-implementacao.md) — como decompor, executar, explicar e concluir cada entrega.

### Qualidade e operação
- [Qualidade e aceite](04-qualidade/qualidade-e-aceite.md) — critérios de pronto, validação e evidências.
- [Ambiente local](05-operacao/ambiente-local.md) — serviços, variáveis e execução local.
- [Guia de documentação](05-governanca/guia-de-documentacao.md) — regras para manter os documentos confiáveis.

### Histórico
Os documentos originais foram preservados em seus novos caminhos. Os arquivos antigos na raiz do repositório agora funcionam como atalhos de compatibilidade para evitar links quebrados.

## 4. Documento que guia a implementação

Antes de iniciar qualquer trabalho, leia nesta ordem:

1. Este índice, para entender a organização.
2. [Status real da implementação](03-entrega/status-implementacao.md), para não repetir o que já existe.
3. [Requisito relacionado](01-produto/requisitos.md) e [fluxo correspondente](01-produto/fluxos-de-usuario.md).
4. [Arquitetura](02-arquitetura/arquitetura-e-diagramas.md), [modelo de dados](02-arquitetura/modelo-de-dados.md) e [decisões técnicas](02-arquitetura/decisoes-tecnicas.md), quando aplicáveis.
5. [Plano e backlog](03-entrega/plano-e-backlog.md), [decomposição](03-entrega/decomposicao-do-backlog.md) e [guia de implementação](03-entrega/guia-de-implementacao.md).
6. [Qualidade e aceite](04-qualidade/qualidade-e-aceite.md).
7. [Ambiente local](05-operacao/ambiente-local.md), se a tarefa exigir execução.

O status de implementação é uma fotografia do momento em que foi verificado. Antes de cada nova tarefa, confira novamente a branch, os arquivos e os testes relevantes.

## 5. Estados oficiais da informação

Use estes estados em requisitos, decisões, backlog e status:

| Estado | Significado |
|---|---|
| **Aprovado** | Definição explicitamente aceita pelo responsável pelo produto. |
| **Proposto** | Recomendação registrada, ainda não aprovada. |
| **Pendente** | Falta decisão, informação ou dependência. |
| **Planejado** | Faz parte do escopo/backlog, mas não há implementação comprovada. |
| **Em andamento** | Implementação iniciada e ainda não concluída. |
| **Implementado** | Código correspondente existe e foi inspecionado. Não significa que foi validado em execução. |
| **Validado** | Critérios de aceite foram executados e há evidências registradas. |
| **Bloqueado** | Não pode avançar por dependência ou problema identificado. |
| **Fora do MVP** | Explicitamente reservado para fase posterior. |

Não use “concluído” como sinônimo de “arquivo criado”. Uma entrega só é validada quando seus critérios foram demonstrados.

## 6. Regras que governam o trabalho

- GitHub é a referência oficial do código e do histórico.
- Não alterar regra de negócio aprovada sem discutir e obter autorização.
- Não introduzir tecnologia ou abstração sem problema concreto que a justifique.
- A API é responsável por validar identidade, autorização e regras de negócio.
- PostgreSQL é a fonte de verdade dos dados transacionais; Redis/BullMQ não substituem o banco.
- A IA sugere; a pessoa responsável decide.
- Falha de IA não pode impedir operações essenciais de solicitações.
- Não afirmar que testes, builds, integrações ou serviços funcionam sem executar a verificação.
- Documentar divergências entre especificação e código em vez de escondê-las.

## 7. Próximo ponto de partida

A próxima atividade não deve ser automaticamente a próxima linha do backlog. Primeiro é necessário resolver as divergências e pendências registradas em [Status real da implementação](03-entrega/status-implementacao.md), especialmente a regra de visibilidade por papel e o escopo técnico da empresa. Depois, selecionar a menor história vertical que possa ser implementada e validada.
