# Especificação funcional de telas

**Estado:** inventário funcional para orientar a implementação; não substitui o Figma nem aprova layout pixel a pixel.  
**Regra:** comportamento e permissões devem seguir requisitos e regras de negócio aprovados.

## 1. Navegação principal

A aplicação deve oferecer acesso às capacidades disponíveis ao papel autenticado. A navegação não é controle de autorização: a API valida cada ação.

## 2. Telas Web

| ID | Tela | Objetivo | Conteúdo/ações | Estados obrigatórios |
|---|---|---|---|---|
| WEB-S01 | Entrada/SSO | Iniciar autenticação | Encaminhar ao Keycloak e retornar ao destino permitido | Carregando, falha de autenticação, retorno |
| WEB-S02 | Fila | Consultar solicitações autorizadas | Lista, paginação, filtros aprovados e acesso ao detalhe | Carregando, sucesso, vazia, erro, nova tentativa |
| WEB-S03 | Criar solicitação | Registrar necessidade | Título, descrição, categoria, prioridade e prazo | Edição, validação, enviando, sucesso, erro recuperável |
| WEB-S04 | Detalhe | Entender e acompanhar solicitação | Campos, estado, criador, equipe, responsável, comentários e histórico | Carregando, não encontrada, sem acesso, erro |
| WEB-S05 | Comentários | Conversar sobre o trabalho | Listar e criar comentário conforme permissão | Carregando, vazio, enviando, erro, sucesso |
| WEB-S06 | Atualização/atribuição | Operar solicitação | Transições e atribuições permitidas | Ação permitida, conflito, erro, sucesso |
| WEB-S07 | Revisão de rascunho IA | Melhorar texto antes do envio | Botão “Revisar com IA”; perguntas, contexto ausente e propostas de texto aplicáveis individualmente | Ocioso, processando, resultado, falha recuperável |
| WEB-S08 | Revisão de triagem IA | Avaliar resultado pós-criação | Resumo, categoria, prioridade e equipe sugeridos; aceitar, editar ou rejeitar | Pendente, processando, disponível, falha, revisada |
| WEB-S09 | Indicadores | Entender operação | Métricas e filtros aprovados | Carregando, sem dados, erro, dados disponíveis |

## 3. Telas Mobile

| ID | Tela | Objetivo | Conteúdo/ações | Estados obrigatórios |
|---|---|---|---|---|
| MOB-S01 | Entrada/SSO | Autenticar com fluxo nativo seguro | Keycloak Authorization Code + PKCE e retorno por deep link | Aguardando, sucesso, cancelado, falha |
| MOB-S02 | Fila | Consultar solicitações autorizadas | Lista compacta, paginação/carregamento progressivo conforme decisão de UX | Carregando, sucesso, vazia, erro |
| MOB-S03 | Criar solicitação | Registrar trabalho | Mesmo contrato e campos do Web | Edição, validação, enviando, sucesso, erro |
| MOB-S04 | Detalhe | Acompanhar solicitação | Dados, comentários e histórico | Carregando, não encontrada, erro |
| MOB-S05 | Comentário/ações | Interagir com solicitação | Ações autorizadas e transições aprovadas | Enviando, sucesso, erro, conflito |
| MOB-S06 | Revisão IA | Revisar sugestão | Apresentar conteúdo e decisões humanas explícitas | Pendente, disponível, falha, revisada |

## 4. Comportamentos transversais

- Toda tela que depende da API deve representar carregamento, sucesso, vazio quando aplicável e erro.
- Erros recuperáveis devem preservar a entrada do usuário.
- Ações de gravação devem prevenir submissões acidentais duplicadas na interface; a API continua responsável por integridade/idempotência.
- A interface deve comunicar quando uma análise de IA está pendente e não simular resultado.
- Sugestões de IA devem ter identificação visual e nunca parecer um dado confirmado.
- Acessibilidade: rótulos, ordem de foco, teclado/leitor de tela, contraste, feedback textual e áreas de toque adequadas.
- Layouts e conteúdos do Figma são referência visual; requisitos e regras aprovadas governam comportamento.
- Não criar telas administrativas, convites, gestão de usuários, anexos ou modo offline completo sem inclusão explícita no escopo.

## 5. Regras que bloqueiam a especificação final

- Multi-tenancy: regra de visibilidade aprovada; implementação do isolamento permanece pendente. Ver ADR-015.
- Matriz de campos editáveis por papel e estado.
- Política de comentários e retenção.
- Métricas e filtros do painel.
- Fluxo final de autenticação Mobile e configuração de deep links.
- Critérios e contrato final das respostas de IA.

Quando essas decisões forem aprovadas, atualizar as telas afetadas e os critérios de aceite antes de implementar.
