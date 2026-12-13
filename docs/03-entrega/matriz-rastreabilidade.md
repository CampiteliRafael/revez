# Matriz de rastreabilidade

**Objetivo:** ligar necessidade de produto à implementação e à evidência de teste.  
**Estado:** matriz inicial; preencher IDs definitivos de teste à medida que os testes forem criados.

## 1. Rastreabilidade por capacidade

| Requisito | Regra/fluxo | Componentes | Backlog | Evidência atual |
|---|---|---|---|---|
| API-01 criar solicitação | BR-01 a BR-07; fluxo de criação | API, contracts, PostgreSQL | A-01 | Rota POST, schema Zod, use case, repository, teste de API/use case/repository presentes |
| API-02 listar solicitações | BR-08/BR-09 e D-01 | API, PostgreSQL | A-02 | GET paginado; filtro por criador para não Operador; divergência organizacional |
| API-03 detalhe | Matriz de leitura; fluxo detalhe | API, Web, Mobile | A-03 | Não encontrado |
| API-04 atualizar/transicionar | Máquina de estados | API, PostgreSQL, clientes | A-04 | Não encontrado |
| API-05 comentar | BR-08/BR-09 | API, PostgreSQL, clientes | A-04 | Modelo Comment existe; endpoints não encontrados |
| API-atribuição | BR-07 | API, PostgreSQL, clientes | A-05 | Relações opcionais existem; fluxo não encontrado |
| WEB-01 fila | Fluxo consulta | Web, API | W-01/W-02 | Página parcial; não consome fila real |
| WEB-02 criação | Fluxo criação | Web, API | W-04 | Formulário e integração presentes em primeira versão |
| WEB-03 detalhes/ações | Detalhe, comentário, estado | Web, API | W-03/W-05 | Não encontrado |
| MOB-01..06 | Fluxos equivalentes mobile | Mobile, API | Fase 4 | Placeholder |
| WRK-01..05 | Fluxo de triagem IA | API, Worker, Redis, PostgreSQL | IA-02 | Worker placeholder; integração não encontrada |
| WEB-04 revisão de rascunho | Diretriz IA | Web, API, Ollama | IA-01 | Não encontrado |
| IA revisão humana | Diretriz IA | Web/Mobile, API, PostgreSQL | IA-02 | Não encontrado |
| DAT-01 eventos | Catálogo de eventos | API, PostgreSQL | D-02 | Evento REQUEST_CREATED implementado; demais pendentes |
| RNF-02 segurança | Segurança e autorização | API, Keycloak, Web/Mobile | Fase 0/2/3/4 | JWT API e início de Web presentes; configuração integrada não validada |
| RNF-08 ambiente | Ambiente local | Docker, pnpm | F-03 | Compose de dependências existe; aplicações não sobem pelo Compose |

## 2. Regra de rastreabilidade

Cada requisito deve:
1. ter um ID estável;
2. apontar para uma regra ou fluxo quando houver;
3. ter uma ou mais histórias de implementação;
4. ter critérios de aceite observáveis;
5. apontar para testes automatizados ou evidência manual;
6. ter estado atualizado sem inferir conclusão pelo estado de outro item.

Uma história pode cobrir vários requisitos, mas a relação deve estar explícita. Um teste pode cobrir vários critérios, desde que os cenários estejam claros.

## 3. Estados

- **Sem implementação:** não foi localizado código funcional.
- **Parcial:** parte do comportamento existe, mas não satisfaz todos os critérios.
- **Implementado:** código funcional localizado; execução ainda pode não ter sido validada.
- **Validado:** critérios demonstrados com evidência registrada.
- **Bloqueado:** depende de decisão, contrato ou componente ainda indisponível.

## 4. Atualização por entrega

Ao concluir uma tarefa, atualizar:
- status do requisito;
- história/tarefa no backlog;
- caminho do código;
- teste(s) e comando(s) executados;
- evidência manual, se aplicável;
- limitações conhecidas.

Não manter cópias completas dos requisitos neste arquivo. Esta matriz é um mapa entre documentos, código e testes.
