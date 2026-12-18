# Design System do Revez

**Estado:** primeira especificação proposta, alinhada à direção visual do Figma; tokens numéricos finais devem ser extraídos/conferidos no arquivo de design antes da implementação visual.
**Referência visual:** [Revez — Produto Web e Mobile](https://www.figma.com/design/VbycOebaX2iUbyfC6WbkLW), frame `00 — Revez UI foundations`.
**Objetivo:** estabelecer linguagem visual e regras de componentes consistentes entre Web e Mobile, sem compartilhar componentes de UI incompatíveis entre plataformas.

## 1. Princípios

1. **Clareza operacional:** destacar solicitação, estado, responsável, prazo e próxima ação.
2. **Consistência:** componentes com mesma finalidade devem manter aparência, comportamento e estados equivalentes.
3. **Acessibilidade:** informação não pode depender somente de cor; foco, teclado, leitor de tela e contraste são requisitos.
4. **Responsividade:** priorizar leitura e ação essencial em telas pequenas; não apenas reduzir o layout desktop.
5. **Feedback previsível:** toda ação assíncrona comunica carregamento, sucesso, erro e possibilidade de recuperação.
6. **IA claramente identificada:** sugestão não pode parecer dado confirmado nem ação executada.
7. **Semântica antes de aparência:** interfaces usam tokens semânticos; não espalhar valores hexadecimais, espaçamentos ou raios arbitrários.

## 2. Direção visual

A direção registrada no Figma é uma interface clara, fundo neutro, verde escuro como identidade e tipografia Inter. O CSS atual da Web ainda usa Arial e não possui tokens ou biblioteca visual formal. Portanto, a implementação ainda não está alinhada ao sistema visual.

Os valores exatos de cor e tipografia devem ser extraídos das variáveis/estilos do Figma. Não inventar hexadecimais neste documento: até a sincronização, os nomes semânticos abaixo são o contrato e os valores ficam marcados como pendentes.

## 3. Tokens de design

### 3.1 Cores semânticas

| Token | Uso |
|---|---|
| `color.background.canvas` | Fundo geral da aplicação |
| `color.background.surface` | Cartões, painéis e áreas de conteúdo |
| `color.background.surface-muted` | Áreas secundárias e agrupamentos |
| `color.text.primary` | Texto principal |
| `color.text.secondary` | Texto auxiliar e metadados |
| `color.text.disabled` | Texto indisponível |
| `color.border.default` | Bordas e divisores |
| `color.border.strong` | Bordas de foco/ênfase quando apropriado |
| `color.brand.primary` | Ação primária e identidade Revez |
| `color.brand.primary-hover` | Hover da ação primária |
| `color.brand.primary-pressed` | Estado pressionado |
| `color.feedback.success` | Confirmação de sucesso |
| `color.feedback.warning` | Atenção e condição que exige cuidado |
| `color.feedback.danger` | Erro, bloqueio ou ação destrutiva |
| `color.feedback.info` | Informação neutra |
| `color.focus.ring` | Indicador visível de foco |

Cores de estado de solicitação (Nova, Em andamento, Aguardando, Concluída) devem ser tokens semânticos próprios, não reutilizar automaticamente feedback de sucesso/erro. A cor deve sempre vir acompanhada de rótulo textual.

### 3.2 Tipografia

- Família principal: **Inter**, conforme direção do Figma.
- Escala recomendada inicial: 12, 14, 16, 20, 24 e 32 px.
- Texto corrido: 14–16 px, com altura de linha confortável.
- Títulos: usar níveis semânticos consistentes; não escolher tamanho apenas pela importância visual.
- Pesos: regular para leitura, medium para ênfase moderada e semibold para títulos/ações.
- Não usar caixa alta como único mecanismo de hierarquia.

A escala é uma proposta inicial; confirmar tamanhos, pesos e line-height com o frame de foundations antes de consolidar os valores no código.

### 3.3 Espaçamento e dimensões

Adotar uma base de 4 px. Escala inicial: 4, 8, 12, 16, 24, 32, 40 e 48 px.
- Espaçamento interno de controles deve ser consistente por tamanho.
- Formulários devem agrupar campos relacionados e manter distância suficiente entre rótulo, controle e mensagem de validação.
- Alinhamentos devem seguir grid e espaçamento, não margens avulsas por componente.

### 3.4 Bordas, raios e elevação

Escala inicial de raio: 4, 8, 12 e 16 px; reservar o formato totalmente arredondado para chips/avatares quando fizer sentido.
- Bordas sutis para separar superfícies.
- Sombras discretas apenas quando indicarem hierarquia/elevação real.
- Não usar sombra como substituto de contraste ou agrupamento.

### 3.5 Breakpoints

Usar os breakpoints do framework escolhido quando forem confirmados no projeto. Até lá, projetar os layouts por comportamento:
- **Mobile:** uma coluna, navegação compacta, ações principais acessíveis sem rolagem horizontal.
- **Tablet:** conteúdo pode usar duas colunas quando houver espaço real.
- **Desktop:** navegação e conteúdo podem se separar; tabelas podem mostrar mais metadados.
- Evitar larguras fixas que provoquem overflow; validar em viewport estreito e amplo.

## 4. Componentes e contratos visuais

Cada componente deve definir propósito, variantes, tamanhos, estados, acessibilidade e comportamento responsivo.

| Componente | Variantes/estados mínimos |
|---|---|
| Button | primary, secondary, tertiary/ghost, danger; default, hover, focus, pressed, disabled, loading |
| TextField | default, filled, invalid, disabled; label, hint e mensagem de erro |
| TextArea | mesmos estados do TextField; limite/contador quando necessário |
| Select | default, open, focus, invalid, disabled |
| Checkbox/Radio | unchecked, checked, focus, disabled |
| Badge/StatusPill | neutro e estados semânticos; sempre com texto |
| Card/Panel | padrão e elevado quando houver hierarquia real |
| Table/ListRow | default, hover, selected, loading, empty |
| Dialog/Sheet | aberto/fechado, foco contido, fechamento acessível |
| Toast/Alert | success, info, warning, danger; texto claro e ação quando aplicável |
| Pagination | atual, anterior/próxima indisponível, carregando |
| Skeleton | placeholder de conteúdo com dimensão semelhante ao conteúdo final |
| EmptyState | explicação e ação seguinte quando existir |
| AIRecommendation | rótulo “Sugestão de IA”, conteúdo proposto, contexto/explicação e ações humanas explícitas |

Não criar um componente genérico com dezenas de variantes sem necessidade. Começar pelos componentes utilizados na primeira fatia vertical: Button, TextField, TextArea, Select, StatusPill, Card, EmptyState, Alert e Skeleton.

## 5. Estados de interface obrigatórios

- **Loading:** indicar operação em andamento e evitar múltiplos envios acidentais.
- **Empty:** explicar por que não há conteúdo e apresentar próxima ação apenas se permitida.
- **Error:** descrever o problema em linguagem simples e oferecer nova tentativa quando segura.
- **Success:** confirmar o resultado sem interromper o fluxo.
- **Disabled:** explicar indisponibilidade quando não for autoexplicativa.
- **Focus:** indicador visível para navegação por teclado.
- **AI pending/failed:** distinguir análise pendente ou falha de uma ausência de sugestão.
- **Tenant suspended:** quando aplicável, comunicar bloqueio de acesso sem revelar dados da organização.

## 6. Regras específicas de produto

- O estado da solicitação deve aparecer como texto e não depender somente da cor.
- Ações disponíveis devem refletir o papel, mas a API continua sendo a autoridade de autorização.
- Sugestões de IA devem ser visualmente separadas dos dados persistidos.
- Aceitar, editar ou rejeitar uma sugestão exige ação explícita; não oferecer “aceitar tudo” sem decisão de produto.
- Não mostrar identificadores internos, claims ou tenantId na interface comum.
- Erros não devem exibir stack traces, SQL, tokens ou detalhes internos.
- Formulários devem preservar dados preenchidos quando ocorrer falha recuperável.

## 7. Acessibilidade

Meta de implementação: WCAG 2.2 nível AA, conforme aplicabilidade.
- Contraste mínimo de 4.5:1 para texto normal e 3:1 para texto grande e componentes/indicadores visuais relevantes.
- Operação completa por teclado na Web, ordem de foco lógica e foco visível.
- Labels programáticos, mensagens de erro associadas aos campos e nomes acessíveis para controles.
- Não usar apenas cor, ícone ou posição para comunicar estado.
- Respeitar preferência de movimento reduzido quando houver animações.
- Alvos de toque adequados no Mobile e espaçamento para evitar acionamentos acidentais.
- Testar com leitor de tela e zoom, além de inspeção visual.

## 8. Web e Mobile

Compartilhar **nomes, tokens semânticos, regras e contratos de comportamento**, mas manter implementações de componentes específicas por plataforma. React DOM e React Native têm diferenças de acessibilidade, layout e interação; não forçar uma biblioteca única de componentes.

A Web deve consumir tokens CSS (custom properties) e componentes React. O Mobile deve mapear os mesmos tokens para estilos React Native. Evitar duplicar valores literais entre plataformas.

## 9. Organização sugerida no código

A estrutura final depende da revisão da aplicação e não deve ser criada antes de confirmar a organização existente. Direção possível:

```text
apps/
  web/
    src/styles/tokens.css
    src/components/ui/
  mobile/
    src/theme/tokens.ts
    src/components/ui/
packages/
  design-tokens/   # somente se o compartilhamento reduzir duplicação real
```

Não criar pacote compartilhado de UI entre Web e Mobile. Um pacote de tokens só deve ser introduzido se houver uma forma simples de manter os valores sincronizados sem acoplar plataformas.

## 10. Governança

- Figma é a referência de composição visual; este documento é o contrato de semântica e uso.
- Atualizar este arquivo e o Figma quando tokens, componentes ou padrões globais mudarem.
- Mudanças de tokens devem ser revisadas quanto a contraste e impacto em todas as telas.
- Componentes devem ter exemplos de estados, não somente a aparência padrão.
- Não adicionar nova biblioteca visual sem avaliar o que já existe na stack e pedir aprovação quando houver impacto arquitetural.
- Toda tela nova deve reutilizar componentes e tokens existentes antes de criar estilos próprios.

## 11. Pendências antes da implementação visual

1. Extrair os valores reais de cor, tipografia, radius, spacing e efeitos do frame `00 — Revez UI foundations`.
2. Definir e documentar os tokens de estado da solicitação.
3. Confirmar quais componentes do Figma são componentes mestres e quais são apenas exemplos.
4. Verificar a acessibilidade dos componentes e variantes existentes no Figma.
5. Implementar tokens CSS/React Native e validar contraste com testes automatizados ou ferramenta de inspeção.
