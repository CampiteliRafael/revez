# Ciclo de vida e máquina de estados da solicitação

**Estado:** estados e transições iniciais registrados nos requisitos; regras de autorização por transição ainda precisam de aprovação final.  
**Fonte canônica:** este documento define o ciclo de vida. Requisitos e interfaces devem referenciá-lo.

## 1. Estados

| Código | Rótulo | Significado funcional |
|---|---|---|
| `NEW` | Nova | Solicitação criada e ainda não iniciada pelo fluxo operacional |
| `IN_PROGRESS` | Em andamento | Trabalho em execução |
| `WAITING` | Aguardando | Trabalho temporariamente depende de informação, pessoa ou condição externa |
| `COMPLETED` | Concluída | Atendimento encerrado |

Os códigos correspondem ao enum `RequestStatus` no Prisma. A interface apresenta os rótulos em português.

## 2. Transições aprovadas no desenho inicial

| Estado atual | Próximo estado | Estado |
|---|---|---|
| Nova | Em andamento | Permitida |
| Em andamento | Aguardando | Permitida |
| Em andamento | Concluída | Permitida |
| Aguardando | Em andamento | Permitida |
| Concluída | Qualquer outro estado | Não permitida no MVP |

Não foi definida transição direta de Nova para Aguardando ou Concluída, nem de Aguardando para Concluída. Não criar essas transições implicitamente.

## 3. Diagrama

```mermaid
stateDiagram-v2
  [*] --> NEW
  NEW --> IN_PROGRESS
  IN_PROGRESS --> WAITING
  IN_PROGRESS --> COMPLETED
  WAITING --> IN_PROGRESS
  COMPLETED --> [*]
```

## 4. Autorização e dados da transição

A API deve validar a transição e a permissão em cada comando. Não confiar em estado enviado pelo cliente nem esconder botões como única proteção.

A matriz final de quem pode executar cada transição precisa ser confirmada junto com D-01 e a matriz de permissões. O requisito atual indica que Operadores atualizam solicitações da empresa; não especifica integralmente se Solicitantes podem cancelar, complementar ou alterar estado.

Toda transição aceita deve:
1. carregar o estado atual persistido;
2. validar o ator e o escopo de acesso;
3. verificar se a transição consta na matriz;
4. persistir o novo estado;
5. registrar evento de histórico na mesma transação;
6. retornar o estado persistido ao cliente.

Se o estado atual mudar entre leitura e gravação, evitar sobrescrever silenciosamente uma atualização concorrente. A estratégia concreta de concorrência deve ser definida na implementação do caso de uso.

## 5. Regras ainda pendentes

- Quem pode mover uma solicitação para Aguardando e se deve informar motivo?
- Quem pode concluir e se conclusão exige comentário ou resolução?
- Solicitantes podem cancelar solicitações?
- Existe reabertura após Concluída em versão posterior?
- Quais campos podem ser editados em cada estado?
- Alterar prazo deve gerar evento próprio?

Até aprovação, não acrescentar novos estados ou transições.
