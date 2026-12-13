# Guia de documentação do Revez

> O índice oficial e a ordem de leitura ficam em [docs/README.md](../README.md). O [glossário](../00-contexto/glossario.md) padroniza termos; a [matriz de rastreabilidade](../03-entrega/matriz-rastreabilidade.md) conecta requisitos, backlog, código e testes.


## 1. Objetivo

Manter uma documentação útil para produto, desenvolvimento, validação e continuidade do Revez. A documentação deve explicar o sistema esperado, justificar decisões, orientar a implementação e refletir o estado real do código.

## 2. Princípios

- Uma informação tem um documento principal; os demais documentos devem referenciá-lo, não copiá-lo.
- Requisito descreve comportamento esperado; ADR registra decisão; backlog organiza trabalho; status registra evidência de implementação.
- Código é a fonte de verdade do comportamento implementado.
- Requisito aprovado não significa funcionalidade implementada.
- Funcionalidade implementada não significa funcionalidade validada.
- Documentação deve ser atualizada junto à mudança que a torna desatualizada.
- Preferir documentos pequenos, com responsabilidade clara e links entre eles.
- Registrar pendências e conflitos explicitamente; não preencher lacunas com suposições.

## 3. Responsabilidade de cada documento

| Documento | Deve responder | Não deve se tornar |
|---|---|---|
| Visão/escopo | Por que o produto existe e para quem | Backlog técnico |
| Requisitos | O que o sistema deve fazer e sob quais regras | Descrição do código atual |
| Fluxos | Como o usuário percorre a experiência | Arquitetura de serviços |
| Arquitetura | Quais componentes existem e como colaboram | Lista de tarefas |
| Modelo de dados | Quais entidades e relações são necessárias/atuais | Substituto do schema Prisma |
| Decisões técnicas | Por que uma escolha foi feita | Tutorial genérico |
| Plano/backlog | O que construir e em que ordem | Prova de implementação |
| Status | O que existe, com evidência e lacunas | Declaração de intenção |
| Qualidade | Como verificar e aceitar | Histórico de execução não realizado |
| Operação | Como executar e operar o sistema | Configuração de produção presumida |

## 4. Estados e rastreabilidade

Cada requisito relevante deve possuir:
- identificador estável;
- descrição verificável;
- origem/justificativa;
- prioridade;
- estado;
- critério de aceite;
- componentes afetados;
- história(s) do backlog relacionada(s);
- testes/evidências quando implementado.

Rastreabilidade mínima:

`Problema → Requisito → Fluxo → Decisão/Arquitetura → História → Código → Teste/Evidência`

Não é necessário criar uma ferramenta de gestão sofisticada para isso. IDs e links Markdown são suficientes no estágio atual.

## 5. Registro de decisões

Decisões com impacto em arquitetura, segurança, dados, custo ou comportamento devem ter registro com:
- identificador e título;
- estado (proposta, aprovada, rejeitada, substituída);
- contexto e problema;
- decisão;
- alternativas consideradas;
- justificativa e trade-offs;
- consequências;
- validação necessária;
- requisitos relacionados.

Não apagar decisões substituídas: marcar como substituídas e apontar a decisão que as substituiu.

## 6. Registro de implementação

O status deve ser atualizado em marcos, citando evidências verificáveis:
- caminhos dos arquivos;
- endpoints;
- migrations;
- testes existentes;
- comandos executados;
- resultados reais;
- limitações.

Não declarar testes aprovados com base na existência de arquivos de teste. Não inferir que uma integração funciona porque existe variável de ambiente ou serviço no Compose.

## 7. Como atualizar a documentação

Ao iniciar uma mudança:
1. Identificar documentos afetados.
2. Confirmar se o requisito já está registrado.
3. Atualizar o requisito/decisão antes de codificar se houver mudança aprovada de comportamento.
4. Atualizar arquitetura/modelo de dados se o desenho mudar.
5. Atualizar backlog e dependências.

Ao concluir:
1. Atualizar status com evidências.
2. Atualizar critérios de aceite se necessário.
3. Registrar limitações e testes não executados.
4. Revisar links internos e evitar conteúdo duplicado.

## 8. Padrão editorial

- Escrever em português claro e objetivo.
- Usar termos consistentes: Solicitação, Solicitante, Operador, Equipe, Sugestão de IA.
- Usar IDs estáveis: REQ, RNF, FL, ADR, EPIC, STORY, TASK, D.
- Preferir tabelas para inventários e matrizes; listas para procedimentos.
- Datas em ISO (`AAAA-MM-DD`) quando houver data técnica.
- Todo documento de estado deve informar data/commit inspecionado.
- Marcar conteúdo ilustrativo e usar dados fictícios.
