# Pedido unificado de produtos e serviços
Problema: produto e serviço em fluxos separados geram nota, estoque e garantia desencontrados.
Desenho: um pedido, itens tipados, garantia como fluxo próprio ligado ao item.
Aprendizado: unificar a entrada não é misturar as regras.

## Diagrama
```mermaid
flowchart LR
  A[Pedido único] --> B[Item produto/serviço]
  B --> C[Estoque]
  B --> D[Garantia]
  B --> E[Ordem]
  C --> F[Nota]
  D --> F
  E --> F
```
## Regras
- Item tipado.
- Garantia por item/série.
- Transição inválida bloqueada no backend.
