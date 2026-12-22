# Pedido unificado de produtos e serviços

## Problema

Produto e serviço vendidos juntos, mas lançados em fluxos separados, geram nota, estoque e garantia desencontrados: a nota sai só do produto, o serviço fica "pra depois", a garantia não sabe a qual item pertence e o cliente recebe dois documentos pra uma compra só. Na hora do problema — troca, garantia, devolução — ninguém reconstrói a venda inteira.

## Contexto

É comum em operação que vende equipamento + instalação, peça + mão de obra, produto + manutenção. O ERP costuma ter módulos separados (vendas, serviços, ordem de serviço) e a tentação é criar um pedido pra cada um. O cliente, porém, fez **uma** compra, com um valor total, um prazo e uma expectativa. O sistema precisa enxergar a venda como o cliente enxerga, sem apagar as diferenças internas entre produto e serviço.

## Desenho

**Um pedido, itens tipados, garantia como fluxo próprio ligado ao item.**

- O pedido é único: um cabeçalho, um cliente, um total, uma condição de pagamento.
- Cada item carrega seu tipo (produto ou serviço) e segue a regra do tipo: produto movimenta estoque e pode ter número de série; serviço gera ordem/execução e não movimenta estoque.
- Garantia não é um campo solto no pedido: é um fluxo ligado ao item (e à série, quando houver), com prazo e cobertura próprios.
- A nota reflete o pedido inteiro, com os itens discriminados conforme a natureza de cada um.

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

- **Item tipado.** O tipo decide o comportamento; nada de item "genérico" que depois ninguém sabe como tratar.
- **Garantia por item/série.** Dois produtos iguais no mesmo pedido podem ter garantias diferentes (um estendido, outro não). A ligação é com o item, não com o pedido.
- **Transição inválida bloqueada no backend.** Faturar serviço não executado, baixar estoque de serviço, cancelar item já faturado: a trava é na regra do servidor, não só escondendo botão na tela. Tela se contorna; backend, não.
- **Cancelamento parcial consciente.** Cancelar o serviço não cancela o produto já entregue — e o total, a nota e o financeiro precisam refletir o cancelamento parcial sem quebrar o resto.

## Casos de borda

- **Produto entregue, serviço reagendado:** o pedido fica parcialmente concluído; status por item, não um status único que mente.
- **Troca em garantia:** o item trocado sai, o novo entra ligado ao mesmo fluxo de garantia, com histórico. Sem criar venda nova fantasma.
- **Devolução só do produto:** estoque volta, financeiro ajusta, serviço executado permanece cobrado. Se o desenho não prevê isso, a devolução vira gambiarra manual.

## Testes que eu faria

| Cenário | Resultado esperado |
|---|---|
| Pedido misto completo | Uma nota, estoque baixado só do produto, ordem gerada só do serviço |
| Faturar serviço não executado | Bloqueado no backend com motivo legível |
| Garantia acionada | Localiza item/série, prazo e cobertura sem caçar em outro módulo |
| Cancelamento parcial | Total e financeiro recalculados, demais itens intactos |

## Aprendizado

Unificar a entrada não é misturar as regras. O pedido é um só pra quem compra; por dentro, cada item continua obedecendo à sua natureza.
