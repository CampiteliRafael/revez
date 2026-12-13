# Regras de negócio

**Estado:** consolidação de regras já registradas; itens explicitamente pendentes não autorizam implementação.  
**Documento de referência:** este arquivo é a fonte canônica das regras. Requisitos e fluxos devem apontar para os IDs abaixo, sem copiar a regra integralmente.

## 1. Atores

| Ator | Identificação | Responsabilidade |
|---|---|---|
| Solicitante | Usuário autenticado que não pertence ao grupo configurado de Operadores | Registrar solicitações e acompanhar/interagir dentro das permissões aprovadas |
| Operador | Usuário autenticado cujo token contém o grupo configurado de Operadores | Atuar na triagem e operação das solicitações dentro do escopo organizacional autorizado |
| Sistema | API, banco e processos assíncronos | Validar regras, persistir alterações e executar tarefas técnicas |
| Assistente de IA | Serviço de apoio acionado pelo usuário ou pelo fluxo assíncrono | Produzir sugestões; não possui autoridade para decidir ou efetivar mudanças operacionais |

O nome do grupo Keycloak é configurável por `KEYCLOAK_OPERATORS_GROUP`. O valor final e o mapeamento de claims devem ser configurados e validados no ambiente.

## 2. Regras consolidadas

| ID | Regra | Estado |
|---|---|---|
| BR-01 | A identidade do criador e do ator vem do token validado pelo servidor; o cliente não escolhe esses identificadores | Aprovado na implementação atual |
| BR-02 | Uma solicitação nasce com estado `NEW` (Nova) | Aprovado e implementado na criação |
| BR-03 | Título e descrição não podem ser vazios; categoria, prioridade e prazo são obrigatórios na criação | Aprovado e implementado na validação atual |
| BR-04 | Categorias: TI, Infraestrutura, Administrativo, Compras e RH | Aprovado; enum implementado |
| BR-05 | Prioridades: Baixa, Média e Alta | Aprovado; enum implementado |
| BR-06 | Estados: Nova, Em andamento, Aguardando e Concluída | Aprovado; enum implementado |
| BR-07 | Equipe e responsável não são obrigatórios na criação; a atribuição ocorre depois por Operador | Aprovado; relações opcionais no schema |
| BR-08 | Solicitante comenta somente nas próprias solicitações | Registrado nos requisitos; implementação pendente |
| BR-09 | Operador pode comentar e operar solicitações dentro do escopo organizacional permitido | Registrado nos requisitos; implementação pendente |
| BR-10 | A IA não altera automaticamente estado, prioridade, categoria, equipe ou responsável | Aprovado como princípio de produto |
| BR-11 | Falha de IA não pode impedir criação, consulta ou atualização essencial de solicitações | Aprovado como requisito de resiliência |
| BR-12 | Eventos de alterações relevantes devem registrar ator e instante | Aprovado como requisito; catálogo e cobertura pendentes |

## 3. Matriz de permissões — versão para aprovação final

A especificação atual contém uma divergência entre escopo organizacional e implementação. Esta matriz separa o que foi registrado nos requisitos do que ainda não pode ser codificado com segurança.

| Ação | Solicitante | Operador | Observação |
|---|---|---|---|
| Criar solicitação | Permitido | Permitido, se necessário ao fluxo | Criador sempre derivado do token |
| Listar solicitações | **Pendente D-01** | **Pendente D-01** | Requisito atual fala em todas da empresa; código limita Solicitante às próprias e não limita Operador por empresa |
| Ver detalhe | Conforme escopo de leitura a aprovar | Conforme escopo de leitura a aprovar | Não existe endpoint de detalhe localizado |
| Comentar | Próprias | Solicitações dentro do escopo permitido | Regras registradas; endpoint não localizado |
| Alterar estado | Pendente de matriz final | Permitido conforme transições | Não existe endpoint de atualização localizado |
| Alterar categoria/prioridade | Pendente | Pendente de campos editáveis | Não presumir que Operador pode alterar todos os campos |
| Atribuir equipe/responsável | Não permitido, salvo decisão futura | Permitido dentro do escopo | Relações existem; fluxo não implementado |
| Aceitar/editar/rejeitar sugestão IA | Não aplicável à triagem operacional | Permitido para sugestão de triagem | IA não aplica a decisão |
| Consultar métricas | Conforme definição de produto | Conforme definição de produto | Escopo e filtros pendentes |

**D-01 — escopo de leitura e empresa:** requisitos descrevem leitura por empresa, mas o schema atual não possui empresa/tenant. O código atual limita Solicitante por `createdById` e não aplica escopo de empresa ao Operador. Antes de alterar a regra, decidir: (a) se o produto opera em uma única organização ou várias; (b) como a organização é identificada; (c) associação de usuários/equipes; (d) se Solicitante vê todas ou somente as próprias solicitações. Até lá, não ampliar acesso.

## 4. Criação da solicitação

Campos obrigatórios:
- título;
- descrição;
- categoria;
- prioridade;
- prazo.

Campos derivados:
- criador: identidade autenticada;
- estado inicial: Nova;
- datas de criação/atualização: geradas pelo servidor.

Campos opcionais no início:
- equipe;
- responsável.

A API deve rejeitar valores fora dos enums e datas fora do formato contratado. A interface pode antecipar validações para experiência, mas a API permanece autoridade.

## 5. Comentários e histórico

- Comentário pertence a uma solicitação e possui autor e instante de criação.
- O autor é derivado do token.
- A política de edição, exclusão, anexos, menções e retenção de comentários ainda não foi aprovada.
- Mudanças relevantes da solicitação devem gerar eventos consistentes com a alteração transacional.
- Eventos técnicos de fila não substituem eventos de domínio visíveis no histórico.

## 6. IA assistiva

- Revisão do rascunho é explícita e opcional antes do envio.
- A revisão não cria solicitação e não persiste o texto do rascunho.
- A triagem posterior à criação ocorre de forma assíncrona.
- Sugestões devem ser estruturadas, identificadas por versão e apresentadas para revisão humana.
- Aceitar, editar ou rejeitar é uma ação humana explícita.
- Não enviar anexos, informações financeiras ou de saúde ao modelo. Remover contatos e credenciais reconhecíveis antes da análise.
- A política para conteúdo proibido, retenção do provedor e modelo local escolhido ainda precisa de decisão.

## 7. Questões que exigem decisão do responsável pelo produto

1. O Revez atende uma única organização por instalação ou várias empresas?
2. Se houver empresas, como usuários e equipes pertencem a elas?
3. Solicitantes consultam todas as solicitações da organização ou somente as próprias?
4. Solicitantes podem editar título, descrição, categoria, prioridade ou prazo depois da criação?
5. Quais campos Operadores podem alterar e em quais estados?
6. Comentários podem ser editados/excluídos? Por quem e até quando?
7. Solicitações concluídas podem ser reabertas em uma versão futura?
8. Qual política de retenção vale para solicitações, comentários, eventos e sugestões de IA?

Não resolver essas questões por conveniência técnica. Atualizar esta matriz após aprovação e registrar mudanças relevantes em decisões técnicas.
