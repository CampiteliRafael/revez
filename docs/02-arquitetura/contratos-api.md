# Contratos da API

**Estado:** inventário do contrato existente e especificação de contratos ainda necessários.  
**Fonte canônica:** este documento descreve a superfície HTTP; OpenAPI deverá ser gerado/mantido a partir dos contratos aprovados e da implementação.

## 1. Convenções

- Base local da API depende da configuração de execução; não fixar URL pública neste documento.
- Transporte: HTTP/JSON.
- Autenticação: access token Bearer emitido pelo Keycloak.
- A identidade do usuário e os grupos são derivados do token validado pela API.
- Schemas compartilhados atuais ficam em `packages/contracts`.
- A API é a autoridade para validação, autorização e regras de domínio.
- Datas: prazo usa data civil no formato ISO `YYYY-MM-DD`; timestamps persistidos usam instante UTC.
- Paginação atual usa `page` e `pageSize`, com padrão 1 e 20 e máximo 100.

## 2. Endpoints encontrados no código

| Método e rota | Autenticação | Comportamento observado | Estado |
|---|---|---|---|
| `GET /me` | Bearer | Retorna informação do usuário autenticado | Implementado; conferir DTO atual antes de alterar |
| `GET /operator-check` | Bearer | Verifica acesso pelo grupo configurado de Operadores | Implementado |
| `POST /requests` | Bearer | Cria solicitação; criador vem do token; retorna `id` e `status: NEW` com HTTP 201 | Implementado |
| `GET /requests` | Bearer | Lista solicitações paginadas; atualmente Solicitante é filtrado por criador e Operador não tem filtro de empresa | Implementado parcialmente; regra aprovada exige todas as solicitações do tenant e o código ainda diverge |

### POST /requests — contrato encontrado

Corpo:
```json
{
  "title": "Projetor da sala não liga",
  "description": "O equipamento não liga antes da reunião.",
  "category": "IT",
  "priority": "MEDIUM",
  "dueDate": "2026-12-20"
}
```

Categorias aceitas: `IT`, `INFRASTRUCTURE`, `ADMINISTRATIVE`, `PURCHASES`, `HR`.  
Prioridades: `LOW`, `MEDIUM`, `HIGH`.

Resposta de sucesso observada:
```json
{
  "id": "identificador-gerado",
  "status": "NEW"
}
```

Status observado: `201` sucesso, `400` payload inválido, `401` ausência/invalidade de autenticação. Erros de persistência passam pelo middleware de erro; catálogo padronizado de erros ainda não foi encontrado.

### GET /requests — contrato encontrado

Query:
- `page`: inteiro >= 1; padrão 1.
- `pageSize`: inteiro entre 1 e 100; padrão 20.

Resposta contém `items` e `pagination`. Os itens atuais incluem identificador, título, descrição, categoria, prioridade, estado, prazo, datas, criador e responsável (este último pode ser nulo). Não há filtros adicionais encontrados no schema atual.

A autorização atual não satisfaz a regra aprovada no ADR-013/ADR-015: ambos os papéis devem consultar todas as solicitações do tenant. Corrigir a implementação sem alterar a regra de negócio.

## 3. Endpoints necessários para o MVP

Os contratos abaixo são necessidades de produto, não rotas já implementadas. Método, path e DTO finais devem ser aprovados antes da implementação.

| Capacidade | Contrato necessário | Regras a definir |
|---|---|---|
| Detalhe | Consultar uma solicitação por identificador | Escopo de leitura; comentários e histórico incluídos ou em recursos separados |
| Comentários | Listar e criar comentários de uma solicitação | Paginação, limites de conteúdo, edição/exclusão e visibilidade |
| Atualização | Alterar campos permitidos da solicitação | Matriz de campos por papel/estado; concorrência |
| Transição | Alterar estado por comando explícito | Matriz da máquina de estados e justificativa de espera/conclusão |
| Atribuição | Definir ou alterar equipe e responsável | Elegibilidade e associação organizacional |
| Sugestão IA | Consultar estado e resultado de triagem | Estados, versão, feedback e autorização |
| Revisão IA | Aceitar, editar ou rejeitar sugestão | Persistência da decisão humana e eventos |
| Métricas | Consultar indicadores operacionais | Fórmula, período, filtros e permissão |

## 4. Envelope de erro — proposta

A API atual ainda não possui catálogo uniforme. Para novos endpoints, adotar um formato consistente somente após revisão do middleware existente. Proposta:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Os dados enviados são inválidos.",
    "details": []
  }
}
```

Códigos candidatos: `VALIDATION_ERROR`, `UNAUTHENTICATED`, `FORBIDDEN`, `NOT_FOUND`, `CONFLICT`, `RATE_LIMITED`, `INTERNAL_ERROR`. Não expor stack trace, token, SQL ou conteúdo sensível na resposta.

## 5. Requisitos de contrato

- Documentar autenticação e scopes/claims relevantes.
- Definir schemas de request/response e exemplos válidos/inválidos.
- Documentar códigos HTTP e erros por endpoint.
- Definir paginação, ordenação, filtros e limites.
- Não retornar campos internos ou dados de outros escopos organizacionais.
- Manter schemas compartilhados alinhados com OpenAPI; evitar contratos duplicados escritos manualmente em Web e Mobile.
- Testar contrato e autorização, não apenas status 200.
- Não documentar endpoint como implementado antes de localizar rota, caso de uso e teste correspondente.
