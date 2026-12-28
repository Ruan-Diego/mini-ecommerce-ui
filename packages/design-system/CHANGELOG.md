# @ruan-diego/mini-design-system

## 0.3.0

### Minor Changes

- Etiquetas (`.pill`) e cabeçalhos de tabela (`.tbl th`) sem maiúsculas nem fonte mono, em 13px, mais fáceis de ler. O fundo do modal e do `.overlay` fica só escurecido, sem desfoque.

## 0.2.1

### Patch Changes

- 18eba0b: Corrige os imports internos do dist sem extensão `.js`, que quebravam o carregamento em Node ESM (por exemplo, no vitest dos microfrontends). O build agora importa o `dist` com o Node para pegar isso.
- `.scroll` agora contém o texto `.sr` que estiver dentro dele. Antes, numa tabela larga no celular, esse texto escapava da rolagem e alargava a página inteira.

## 0.2.0

### Minor Changes

- 7b597ee: Fase 0: design-system com Input, Card, Pill, Chip, Modal, QuantityStepper e ProductObject, tokens de raio, espaçamento e alvo de 44px; event-contracts com `emit` e `on` avulsos e trava de compatibilidade dos payloads no typecheck.
