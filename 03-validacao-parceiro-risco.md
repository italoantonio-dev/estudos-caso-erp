# Validação de parceiro de risco

## Problema

Venda aberta pra parceiro com risco conhecido — inadimplência anterior, limite estourado, cadastro bloqueado — só aparece no financeiro, tarde demais: mercadoria separada, nota emitida, às vezes já entregue. Aí o problema deixa de ser "não vender" e vira "cobrar de quem já devia".

## Contexto

Quem vende quer vender; quem cobra quer receber. Se a informação de risco vive só no financeiro, o vendedor abre o pedido sem saber, e a trava chega como surpresa e atrito entre áreas. O ponto certo da validação é a **abertura** do pedido, com motivo legível pra quem está na tela — não um erro genérico que a pessoa tenta contornar.

## Desenho

**Validação na abertura, motivo legível, exceção autorizada e registrada.**

- Ao abrir pedido pra parceiro com risco, o sistema bloqueia e diz o porquê em linguagem de operação ("parceiro com títulos vencidos há mais de X dias", "limite de crédito excedido"), sem expor dado que o vendedor não precisa ver.
- Bloqueio não é beco sem saída: existe caminho de exceção, com aprovador definido, validade e registro. Venda estratégica pra parceiro em risco pode fazer sentido — desde que alguém com alçada decida e fique registrado quem decidiu.
- A validação roda no backend. Se for só na tela, qualquer integração, importação ou API furam a regra.

## Diagrama

```mermaid
flowchart TD
  A[Abertura] --> B{Risco?}
  B -- sim --> C[Bloqueia]
  B -- não --> D[Segue fluxo normal]
  C --> E[Exceção autorizada com aprovador/validade]
  E --> D
```

## Regras

- **Validação no backend**, valendo pra tela, API e importação.
- **Exceção auditada:** aprovador, data, validade e motivo. Exceção sem validade vira liberação permanente disfarçada.
- **Motivo legível, dado mínimo.** Quem vende precisa saber que está bloqueado e por qual categoria de risco; não precisa do extrato financeiro inteiro do parceiro.
- **Risco recalculado, não congelado.** Parceiro que regularizou volta a comprar sem depender de alguém lembrar de desbloquear na mão — ou, se o desbloqueio for manual, ele também é registrado.

## Casos de borda

- **Pedido aberto antes do bloqueio, faturado depois:** a validação precisa reaparecer no faturamento, senão basta abrir o pedido "antes" pra furar a regra.
- **Exceção vencida com pedido em andamento:** o fluxo para e pede nova decisão; não segue no automático.
- **Parceiro novo sem histórico:** ausência de risco conhecido não é risco zero; limite inicial menor é regra de negócio, não do sistema — mas o sistema precisa suportar a regra.

## Testes que eu faria

| Cenário | Resultado esperado |
|---|---|
| Parceiro com risco abre pedido | Bloqueio na abertura, motivo legível |
| Exceção aprovada dentro da validade | Pedido segue, registro completo |
| Exceção vencida | Bloqueia de novo, pede nova aprovação |
| Tentativa via API/importação | Mesma validação do backend |
| Parceiro regularizado | Volta ao fluxo normal conforme a regra |

## Aprendizado

Trava com exceção auditada vira processo. Trava sem exceção vira contorno; exceção sem auditoria vira bagunça. O desenho bom tem os dois lados.
