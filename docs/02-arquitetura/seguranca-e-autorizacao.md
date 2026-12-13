# Segurança, identidade e autorização

**Estado:** direção de autenticação aprovada; configuração completa e modelo organizacional ainda pendentes.  
**Princípio:** autenticação confirma identidade; autorização decide o que essa identidade pode fazer. São controles diferentes.

## 1. Fronteiras de confiança

- Web e Mobile são clientes não confiáveis para decisões de permissão.
- API é a fronteira de autorização e validação de regras.
- PostgreSQL guarda dados transacionais.
- Redis/BullMQ transporta trabalhos assíncronos, não substitui autorização nem banco.
- Ollama/provedor de IA é uma fronteira de processamento de conteúdo e deve receber apenas dados minimizados.
- Tokens e segredos não podem aparecer em logs, traces, respostas ou repositório.

## 2. Autenticação atual

A API usa `jose` para validar JWT por JWKS remoto. A validação atual verifica:
- assinatura por chave publicada pelo issuer;
- issuer esperado;
- audience esperada;
- expiração/claims validadas pela biblioteca;
- presença de `sub`;
- formato da claim `groups`, quando presente.

Variáveis:
- `KEYCLOAK_ISSUER`;
- `KEYCLOAK_AUDIENCE`;
- `KEYCLOAK_OPERATORS_GROUP`.

O identificador autenticado usado pela API é `sub`. A aplicação faz upsert mínimo de User ao criar uma solicitação. Não inferir que todos os perfis estão provisionados previamente.

## 3. Papéis

O papel Operador é derivado da presença do grupo configurado em `groups`. Usuários autenticados sem esse grupo são tratados como Solicitantes pelo fluxo atual.

A configuração Keycloak precisa confirmar:
- realm e client corretos;
- issuer público alcançável pelo backend;
- audience presente no access token;
- mapper de grupos que produz a claim `groups`;
- nome/caminho do grupo Operadores;
- comportamento quando grupos estão ausentes;
- ciclo de vida de usuários e associação a equipes/organizações.

Não confiar em papel enviado no corpo, query, cabeçalho customizado ou estado local do cliente.

## 4. Sessão dos clientes

A Web já possui inicialização do Keycloak com fluxo PKCE S256 e atualização de token no AuthProvider. Revisar armazenamento de tokens e comportamento de logout/expiração antes de considerar o fluxo validado.

A autenticação Mobile não está implementada no snapshot analisado. A solução deverá usar fluxo apropriado para aplicação nativa (Authorization Code com PKCE e redirecionamento seguro), evitando client secret embutido no aplicativo. A biblioteca e a configuração final precisam ser escolhidas e testadas antes da implementação.

A API recebe access token Bearer. Não assumir que a API mantém sessão de usuário; ela valida cada token recebido.

## 5. Autorização

- Aplicar autorização em cada endpoint e em cada recurso, não apenas na navegação.
- Verificar escopo de leitura/escrita antes de carregar ou modificar o recurso.
- Para listas, aplicar filtros de autorização na consulta ao banco, evitando carregar tudo e filtrar depois.
- Para comentários, verificar acesso à solicitação pai.
- Para atribuições, verificar se equipe e responsável são elegíveis no escopo organizacional.
- Para sugestões de IA, verificar o mesmo escopo da solicitação associada.
- Respostas não devem revelar se um recurso inacessível existe, conforme política de erro a definir.
- Testar acesso horizontal (outro usuário/empresa), vertical (papel inadequado) e acesso direto por ID.

## 6. D-01 — isolamento organizacional

Os requisitos falam em solicitações da empresa, mas o schema atual não possui entidade de empresa/tenant. Não existe isolamento organizacional confiável apenas com o grupo global de Operadores.

Antes de construir autorização multiempresa, decidir:
1. uma instalação representa uma organização ou várias;
2. fonte confiável da associação usuário-organização;
3. associação equipe-organização;
4. se usuários podem participar de várias organizações;
5. como o contexto organizacional é selecionado/validado;
6. índices e constraints necessários para impedir referências cruzadas.

Não adicionar coluna tenantId sem definir essas regras. Até a decisão, registrar a divergência e limitar qualquer mudança ao comportamento já aprovado.

## 7. Proteção de dados e IA

- Enviar somente título e descrição quando a análise exigir esses dados.
- Remover contatos e credenciais reconhecíveis.
- Excluir dados financeiros, de saúde e anexos.
- Não registrar prompt completo ou resposta sensível em logs.
- Confirmar política de retenção do modelo e licença do modelo local.
- Não expor Ollama diretamente à rede pública; manter acesso restrito ao ambiente interno.
- Não tratar saída do modelo como conteúdo confiável: validar schema e exibir como sugestão.
- Definir limites de tamanho, timeout e controle de abuso para chamadas de IA.

## 8. Checklist de segurança por entrega

- [ ] Token validado na API; issuer, audience, assinatura e expiração.
- [ ] Identidade/ator sempre derivado do token.
- [ ] Autorização server-side para papel e recurso.
- [ ] Testes de acesso horizontal e vertical.
- [ ] Validação de payload/query e limites de tamanho.
- [ ] Segredos fora do Git e rotação documentada.
- [ ] CORS e origens configurados explicitamente por ambiente.
- [ ] Logs sem tokens, credenciais ou conteúdo sensível.
- [ ] Dados enviados à IA minimizados.
- [ ] Erros não expõem detalhes internos.
- [ ] Dependências e imagens base revisadas no CI.

Este documento não constitui certificação de segurança. A revisão deve acompanhar a implementação e os ambientes reais.
