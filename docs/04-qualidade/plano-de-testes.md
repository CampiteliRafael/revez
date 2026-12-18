# Plano de testes

**Estado:** estratégia proposta; parte dos testes unitários e HTTP já existe. Este plano não afirma que as suites passaram.

## 1. Objetivos

- Proteger regras de negócio e autorização.
- Detectar regressões nos contratos entre API, Web e Mobile.
- Verificar persistência e integridade transacional.
- Garantir que falhas de IA/fila não interrompam operações essenciais.
- Manter evidência reprodutível de aceite.

## 2. Níveis de teste

| Nível | O que comprova | Ferramenta/direção |
|---|---|---|
| Unitário | Regra isolada, validação e transição | Vitest |
| Integração | Interação real com PostgreSQL, Redis e adaptadores | Vitest + dependências de teste |
| HTTP/API | Status, schemas, autenticação, autorização e erros | Supertest |
| Contrato | Compatibilidade entre OpenAPI, schemas compartilhados e clientes | Testes de contrato |
| Componentes | Estados e interações Web/Mobile | Testing Library |
| E2E | Jornada real de ponta a ponta | Playwright para Web; estratégia Mobile a definir |
| IA | Schema, regressão e qualidade sobre conjunto de referência | Harness versionado a definir |
| Manual | Acessibilidade, emulador, rede lenta e configuração Keycloak | Checklist documentado |

## 3. Cenários prioritários da API

### Autenticação/autorização
- Sem Authorization: rejeitar.
- Bearer malformado/expirado/assinatura inválida: rejeitar.
- Token válido sem sub: rejeitar.
- Usuário sem grupo de Operadores não deve executar ação restrita.
- Usuário com grupo deve ser reconhecido conforme configuração.
- Acesso a recurso de outro escopo deve ser negado após D-01.
- A autorização deve ser testada em acesso direto por ID, não somente em listagem.

### Criação
- Payload válido cria uma solicitação Nova.
- Campos obrigatórios ausentes/vazios são rejeitados.
- Categoria/prioridade fora do enum são rejeitadas.
- Data fora do formato contratado é rejeitada.
- Criador vem do token, não do body.
- Solicitação e evento REQUEST_CREATED são persistidos atomicamente.
- Falha ao gravar evento não deixa solicitação criada sem histórico inicial.

### Listagem
- Defaults page=1/pageSize=20.
- Limite máximo pageSize=100.
- Página e tamanho inválidos são rejeitados.
- Paginação retorna totalItems e totalPages coerentes.
- Resultados e contagem aplicam exatamente o mesmo filtro de autorização.
- Casos de isolamento organizacional após D-01.

### Detalhes, comentários e operações futuras
- Recurso inexistente.
- Acesso permitido e negado.
- Comentário vazio ou acima do limite.
- Ator derivado do token.
- Transição permitida e proibida.
- Duas atualizações concorrentes.
- Atribuição a equipe/responsável inexistente ou inelegível.
- Evento correspondente persiste na mesma transação.

## 4. Cenários Web

- Usuário não autenticado é encaminhado ao fluxo de login.
- Token expirado/refresh falho tem comportamento previsível.
- Formulário valida campos e envia contrato correto.
- Erro de rede preserva entrada do usuário.
- Fila apresenta carregamento, vazio, erro, paginação e dados reais.
- Ações indisponíveis não são exibidas como disponíveis; API continua protegendo acesso.
- Sugestão IA não é aplicada sem ação explícita.
- Acessibilidade básica: labels, foco, teclado, feedback de erro e contraste.

## 5. Cenários Mobile

- Login por Authorization Code + PKCE após definição da biblioteca.
- Retorno do deep link e cancelamento de autenticação.
- Armazenamento seguro de tokens.
- Carregamento, vazio, erro e recuperação de rede.
- Navegação entre fila, detalhe, criação e histórico.
- Mesmas permissões efetivas da API.
- Validação em emulador e dispositivo disponível.

## 6. Worker e IA

- Job válido executado.
- Job duplicado não duplica resultado.
- Worker reiniciado durante processamento.
- Timeout do modelo.
- Modelo indisponível.
- JSON inválido ou enum fora do domínio.
- Retentativa esgotada e falha consultável.
- Solicitação criada continua disponível mesmo quando Redis/IA falham.
- Decisão humana não é sobrescrita por reprocessamento.
- Conteúdo sensível é removido antes do envio.
- Métricas de avaliação são calculadas sobre dataset versionado.

## 7. Dados de teste

- Usar usuários, equipes e solicitações fictícios.
- Não copiar produção nem dados pessoais reais.
- Cobrir Solicitante, Operador e, após D-01, usuários de organizações distintas.
- Seed deve ser repetível e não depender de IDs externos fixos sem justificativa.

## 8. Execução e relatório

Para cada entrega, registrar comando exato, ambiente, resultado e limitações. Distinguir teste não executado, falho, bloqueado e aprovado. Não usar mocks como única evidência de integração com banco ou provedor externo.

## 9. Portões de qualidade

- API: regras, validação, autenticação e autorização testadas.
- Web: componentes críticos e jornada de criação/listagem/detalhe testados.
- Mobile: autenticação e fluxo essencial testados em runtime.
- Worker: idempotência, retentativa e falhas testadas.
- MVP: E2E dos fluxos críticos e checklist de segurança executados.
