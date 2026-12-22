# Conciliação financeira com histórico

## Problema

Conciliar extrato bancário com o financeiro sem histórico legível vira adivinhação: lançamentos com descrição vazia ou genérica ("pagamento", "transferência"), valores iguais no mesmo dia, tarifa misturada com principal. A pessoa concilia no olho, força o match pra fechar o mês, e o erro aparece depois como diferença que ninguém explica.

## Contexto

Conciliação é o momento em que o sistema prova que o dinheiro que ele acha que tem é o dinheiro que o banco diz que tem. Pra essa prova funcionar, cada lançamento precisa carregar sua origem: de onde veio, qual documento, qual regra o gerou. Histórico é esse rastro. Sem ele, a tela de conciliação vira um quebra-cabeça; com ele, vira conferência.

## Desenho

**Histórico padronizado, origem, documento e regra de match. Divergência classificada, nunca forçada.**

- Todo lançamento financeiro nasce com histórico padronizado: origem (manual, integração, baixa automática), documento relacionado e descrição em formato consistente.
- O match extrato × financeiro segue regra explícita: valor + data + documento/chave quando houver. Match forte concilia sozinho; match fraco vai pra fila.
- O que não casa não é forçado: é **classificado** — diferença de valor, lançamento só no extrato, só no financeiro, duplicidade suspeita, tarifa não lançada. Cada classe tem um caminho de resolução diferente.

## Diagrama

```mermaid
flowchart LR
  A[Extrato + financeiro] --> B{Match?}
  B -- sim --> C[Conciliado]
  B -- não --> D[Divergência classificada]
  D --> E[Fila humana]
```

## Regras

- **Histórico padronizado na origem.** Não adianta pedir capricho na conciliação se o lançamento nasce bagunçado. O padrão se impõe onde o dado nasce: integração, baixa, lançamento manual com modelo.
- **Divergência nunca forçada.** Conciliar pra "fechar" escondendo diferença transfere o problema pro mês seguinte, maior.
- **Match fraco não concilia sozinho.** Valor igual e data igual, sem documento, é candidato — principalmente com valores redondos e recorrentes.
- **Reabertura registrada.** Desconciliar um lançamento já conciliado exige motivo e fica no histórico; senão o rastro perde o valor.

## Casos de borda

- **Tarifa bancária sem lançamento interno:** classe própria, lançamento gerado a partir da divergência, não ajuste solto.
- **Dois pagamentos iguais no mesmo dia:** ambiguidade clássica; documento/chave decide, sem documento vai pra humano.
- **Baixa parcial:** extrato mostra o valor pago, financeiro mostra o título inteiro; a conciliação precisa enxergar a baixa, não só o título.
- **Lançamento estornado:** extrato tem ida e volta; conciliar só a ida deixa a volta órfã.

## Testes que eu faria

| Cenário | Resultado esperado |
|---|---|
| Match com documento e valor | Concilia automático |
| Valor igual sem documento, dois candidatos | Fila humana |
| Só no extrato (tarifa) | Divergência classificada, caminho de lançamento |
| Diferença de centavos | Classificada, nunca forçada |
| Desconciliar | Exige motivo, registra no histórico |

## Aprendizado

Conciliação é problema de dado antes de ser problema de tela. Histórico padronizado na origem transforma o fechamento do mês de investigação em conferência.
