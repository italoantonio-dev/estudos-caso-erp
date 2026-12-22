# Relatório de saldo devedor

## Problema

Contas a pagar agrupado por vencimento não mostra o tamanho real da dívida: título parcialmente pago aparece pelo valor cheio ou some da lista, título vencido se mistura com o que vence amanhã, e ninguém responde com segurança à pergunta simples: "quanto a gente deve, de verdade, hoje?"

## Contexto

Gestão de caixa precisa de duas visões diferentes: **quando** vence (fluxo) e **quanto** se deve (saldo). Relatório por vencimento responde a primeira; saldo devedor responde a segunda. Misturar as duas — ou derivar uma da outra sem cuidado — produz número que parece certo e não é, principalmente quando há baixa parcial, renegociação e corte de data.

## Desenho

**Saldo aberto com baixas parciais, filtros de empresa, parceiro, data de corte e situação.**

- Saldo de cada título = valor original − baixas até a data de corte. Título parcialmente pago entra pelo que falta, não pelo cheio nem por zero.
- Filtros que a operação realmente usa: empresa, parceiro/fornecedor, data de corte e situação (vencido × a vencer, separados sempre).
- O total do relatório precisa amarrar com a soma dos títulos listados. Relatório que não amarra com o detalhe é enfeite.

## Diagrama

```mermaid
flowchart LR
  A[Títulos] --> B[Saldo (fórmula)]
  B --> C[Filtros]
  C --> D[Relatório validado]
```

## Regras

- **Corte retroativo: só baixas até o corte.** Pedir o saldo "como estava em 31/10" exige somar apenas baixas com data até 31/10. Usar as baixas de hoje pra reconstruir o passado apaga dívida que existia na data — erro clássico e silencioso.
- **Vencido e a vencer separados.** São decisões diferentes: vencido é problema (negociar, priorizar), a vencer é planejamento. Somar os dois num número só esconde a urgência.
- **Baixa parcial visível.** O relatório mostra valor original, baixado e saldo. Só o saldo, sem o caminho, impede conferência.
- **Renegociação não duplica.** Título renegociado que gera título novo precisa baixar/encerrar o antigo no desenho; senão a dívida conta duas vezes.

## Casos de borda

- **Título pago depois do corte, consultado retroativamente:** na data do corte ele estava aberto; o relatório retroativo tem que mostrá-lo aberto.
- **Desconto/juros na baixa:** o saldo zera com valor baixado diferente do original; a diferença precisa estar classificada (desconto obtido, juros pagos), não sumir.
- **Provisão × título confirmado:** compromisso estimado não é dívida confirmada; misturar os dois infla o saldo. Se entrar, entra separado e rotulado.

## Testes que eu faria

| Cenário | Resultado esperado |
|---|---|
| Título com baixa parcial | Saldo = original − baixado, caminho visível |
| Corte retroativo | Só baixas até o corte entram |
| Vencido × a vencer | Subtotais separados, total amarra com detalhe |
| Renegociação | Dívida contada uma vez |
| Filtro por empresa/parceiro | Total recalcula e amarra |

## Aprendizado

Saldo certo depende de corte e baixa, não só de vencimento. A pergunta "quanto devemos?" só tem resposta confiável quando a fórmula, a data e o detalhe estão explícitos no relatório.
